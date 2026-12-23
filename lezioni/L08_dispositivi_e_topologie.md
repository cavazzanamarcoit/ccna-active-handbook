<a id="l08"></a>
# Lesson 8 · Devices and topologies

*Part II · How messages travel*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural break is after section 8.4. |
| **You need** | A notebook, a pencil, and the diagram of your home network from activity A-L03-01. |
| **Before this lesson** | [L07 Shared rules: protocols and layers](L07_protocolli_e_livelli.md): which layer switches and routers work at. |
| **CCNA v2.0 exam** | No exam objective of its own, but device roles, symbols, and architectures (two-tier, three-tier, and spine-leaf) are the vocabulary of all of domain 1 and of many questions in domain 2. |

**By the end of this lesson, you will be able to:**

1. recognize the role of a **switch**, **router**, **access point**, **wireless controller**, **firewall**, and **server**;
2. read and draw a network diagram with the **standard symbols**;
3. tell apart the star, extended star, mesh, and point-to-point **topologies**;
4. describe a **two-tier and a three-tier campus** network and a **spine-leaf data center** network;
5. choose the right architecture for a simple case.

---

<a id="l08_1"></a>
## 8.1 Today's problem: “send me a diagram”

Rossi's Garage wants to grow: cameras in the parking lot, Wi-Fi in the storeroom, maybe one day a second site. Marta calls an installer for a quote, and the installer asks for the first thing every technician asks for:

> “Can you send me a diagram of the network as it is now?”

Marta has no idea where to start. You do, almost: in L03 you made an inventory of your own home. Today you learn to write it in the language that all technicians read, and to recognize the shapes that networks take when they get big.

<a id="l08_p"></a>
### Take a guess

<a id="p-l08-01"></a>
**Take a guess · P-L08-01** · *prediction*

A company with 500 employees needs the same services as Marta's little box: switch, Wi-Fi, router. What do you think its network looks like?

- **A.** One all-in-one box, bigger and more powerful.
- **B.** Separate devices, one for each job, often in pairs so that the network keeps running if one fails.
- **C.** Five hundred little boxes, one per employee.
- **D.** No network devices: everything connects directly to the Internet.

<a id="p-l08-02"></a>
**Take a guess · P-L08-02** · *prediction*

In today's wired local networks, what is the most common shape for the connections?

- **A.** A single long cable that everyone attaches to, one after another.
- **B.** A closed ring, with messages going around in a circle.
- **C.** Each device has its own cable to a central switch, like the rays of a star.
- **D.** Each device is connected directly to all the others.

The answers will come in sections 8.2 and 8.4.

<a id="l08_r"></a>
### What you need to know already

<a id="r-l08-01"></a>
**Quick check · R-L08-01**

Which layer does a switch work at? And a router?

<details>
<summary>Feedback</summary>

A **switch** works at Layer **2** (it reads the MAC addresses in frames), a **router** at Layer **3** (it reads the IP addresses in packets). Reread [7.7 in L07](L07_protocolli_e_livelli.md#l07_7).

</details>

<a id="r-l08-02"></a>
**Quick check · R-L08-02**

Which four devices does the provider's box contain?

<details>
<summary>Feedback</summary>

A **switch**, an **access point**, a **router**, and a **modem**. Reread [3.5 in L03](L03_che_cos_e_una_rete.md#l03_5).

</details>

---

<a id="l08_2"></a>
## 8.2 Network devices, one for each job

At home and in small offices, all the jobs of the network are done by one little box. When a network grows, each job needs more power, more ports, more control, and above all it must **keep running**. Here is the answer to **P-L08-01**: it is **B**. Business networks use **separate devices**, one for each task, and the most important ones often come **in pairs**: if one fails, the other carries on. A bigger box (**A**) would be a single point of failure. Five hundred little boxes (**C**) would create five hundred disconnected networks. And connecting everything directly to the Internet (**D**) is not possible: every device needs a local network to reach the router, and that network also has to be protected.

<a id="t-l08-01"></a>
**Table 8.1 · T-L08-01** · network devices and their jobs

| Device | Job | Layer | You will study it in |
| --- | --- | --- | --- |
| **Host** (endpoint): PCs, phones, printers, cameras, servers | Uses the network: it is a sender or a recipient | all | L03 |
| **Switch** | Connects the devices of a local network; delivers each frame to the right port | 2 | L12 |
| **Layer 3 switch** (*multilayer*) | A switch that can also route between networks, like a router, but with many ports and at very high speed | 2 and 3 | L36 |
| **Router** | Connects different networks and chooses the path; often connects the company network to the WAN or to the Internet | 3 | L34 |
| **Access point** (AP) | Brings Wi-Fi devices into the wired network | 1 and 2 | L49 |
| **Wireless controller** (WLC) | Manages tens or hundreds of access points from a single place | — | L50 |
| **Firewall** | Allows or blocks traffic based on rules; separates the internal network from the outside | 3 and above | L53, L56, L73 |
| **Server** | A host that offers services: files, shop software, email, websites | all | — |

A few more words about the two new devices.

- The **firewall** is the network's “doorkeeper”: it checks who comes in and who goes out, following a set of rules. Modern firewalls, called *next-generation* firewalls (NGFW), also recognize **applications** (not just addresses) and often include a system that recognizes known attacks (IPS, *Intrusion Prevention System*). Marta's little box has a simple firewall, built into the router.
- The **wireless controller** is useful when there are many access points. Instead of configuring them one by one, you configure them just once, on the controller, which then distributes the settings. Access points managed this way are called *lightweight*; those that do everything on their own, like the one in your home, are called *autonomous*.

<a id="q-l08-01"></a>
**Stop and try · Q-L08-01** · *single choice*

A company wants to block access from the outside to all its PCs, leaving only its web server reachable. Which device does this job?

- **A.** The firewall.
- **B.** The access point.
- **C.** The switch.
- **D.** The wireless controller.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: allowing or blocking traffic based on rules is the firewall's job.
- **B.** The access point connects Wi-Fi devices to the network.
- **C.** The switch delivers frames within the local network; it does not apply rules about who can come in from outside.
- **D.** The controller manages the access points.

</details>

---

<a id="l08_3"></a>
## 8.3 The standard symbols

In network diagrams, each device has its own symbol. Cisco's symbols are so widely used that they have become a standard in practice, and you need to recognize them to read any diagram, including one in an exam question.

<a id="f-l08-01"></a>
**Figure 8.1**

![Table of network symbols: switch with arrows pointing in opposite directions, cylinder-shaped router with arrows, access point with waves, brick-wall firewall, tower server, PC, printer, cloud for the Internet; different lines for cable, WAN, and Wi-Fi.](../figure/L08/F-L08-01.svg)

The most common symbols in network diagrams, each with the name of the device.

A diagram can show two different things, and it is good practice to say which one.

- A **physical diagram** shows where the devices are and how the cables are connected: which port goes where, in which room, in which rack.
- A **logical diagram** shows how the data travels: which networks there are, with which addresses, and where the boundaries between networks lie.

For now we will draw physical diagrams; logical ones will come in Part III, together with addresses.

<a id="es-l08-01"></a>
**Worked example · ES-L08-01** · the diagram of Rossi's Garage

Here is how to draw the garage's network as it is today, starting from the inventory.

1. **Inventory.** Three PCs (one is the PC that runs the shop software), a printer on Wi-Fi, Marta's phone on Wi-Fi, the provider's box, the line to the Internet.
2. **Taking the box apart.** In the diagram we draw it as **a router** together with **a switch** and **an access point**, all inside the box: that way you can see who does what. (We leave out the modem to keep the diagram simple: it only adapts the signals to the provider's line.) Many technicians draw the whole box as a single router symbol labeled “modem-router”: that is fine too, as long as the label is there.
3. **Connections.** Solid lines from the three PCs to the switch; wavy lines from the printer and the phone to the access point; from the router, a line to an “Internet” cloud.
4. **Labels.** Next to each device, its name and, once we know them, its address and port.

<a id="f-l08-02"></a>
**Figure 8.2**

![Diagram of the garage: inside the provider's box there are a router, a switch, and an access point. Three PCs are connected to the switch by cable, the printer and the phone to the access point over Wi-Fi, and the router is connected to the Internet by a 100/20 Mbit/s line.](../figure/L08/F-L08-02.svg)

The network of Rossi's Garage drawn with the standard symbols: inside the provider's box are a router, a switch, and an access point (the modem is not shown).

<a id="a-l08-01"></a>
**Activity · A-L08-01** · your diagram, the professional version

Take the diagram of your home that you drew in L03 (A-L03-01) and redraw it with the standard symbols:

1. split the modem-router into its separate devices, as in ES-L08-01;
2. use solid lines for cables and wavy lines for Wi-Fi;
3. add the “Internet” cloud;
4. in the top right corner, write “physical diagram” and the date.

<details>
<summary>What to expect</summary>

You will get a diagram in the shape of a **star**: all the devices come together at the modem-router. If you have a Wi-Fi extender or a switch behind the TV, you will see a star with a “little star” attached: that is the extended star of section 8.4. Keep the diagram: with the addresses you will find in L13, you can also make a logical diagram from it.

</details>

---

<a id="l08_4"></a>
## 8.4 Topologies: the shapes of networks

A **topology** is the shape formed by the connections. Here are the main ones.

<a id="f-l08-03"></a>
**Figure 8.3**

![Five topologies: a star with a switch in the center, an extended star with switches connected to a central switch, a full mesh with four routers all connected to each other, a partial mesh with only some of the connections, and point-to-point with two routers.](../figure/L08/F-L08-03.svg)

Star, extended star, full mesh, partial mesh, and point-to-point.

| Topology | How it is built | Strengths | Weaknesses | Where you find it |
| --- | --- | --- | --- | --- |
| **Star** | Each device has a cable to a central device | Simple; a broken cable stops only one device | If the center fails, everything stops | Every local network |
| **Extended star** | Several stars connected to one center | Grows easily, floor by floor | The center is still critical | Offices on several floors, campuses |
| **Full mesh** | Each device is connected to all the others | Maximum redundancy: many alternative paths | Expensive: the number of links grows quickly | A few very important devices |
| **Partial mesh** | Only some of the possible direct links between devices | A good compromise | It has to be designed | WANs between many sites |
| **Point-to-point** | Two devices connected directly | Extremely simple | Connects only two points | Links between routers, between sites |

Here is the answer to **P-L08-02**: it is **C**, the **star**. Shapes **A** (a single cable, called a *bus*) and **B** (the ring) were common in the first local networks, but today they are history: a single fault could stop everyone. **D** is the full mesh: excellent for a few critical devices, unthinkable for hundreds of PCs.

**How many links does a full mesh need?** With *n* devices, each one connects to the other *n* − 1; but each cable serves two devices, so the number of links is:

**links = n × (n − 1) ÷ 2**

With 4 routers: 4 × 3 ÷ 2 = **6**. With 10 routers: 10 × 9 ÷ 2 = **45**. With 50: 50 × 49 ÷ 2 = **1,225**. That is why a full mesh is used only for a small number of devices.

<a id="q-l08-02"></a>
**Stop and try · Q-L08-02** · *calculation*

How many links do you need to connect **6** routers in a full mesh?

<details>
<summary>Feedback</summary>

**15.** 6 × 5 ÷ 2 = 30 ÷ 2 = 15.

If you got 30, you forgot to divide by 2: each cable connects **two** routers, and you counted it twice. If you got 36, you calculated 6 × 6: a router does not connect to itself.

</details>

> **Break.** If you need one, stop here. When you come back, try drawing from memory an extended star with one center and two “little stars”.

---

<a id="l08_5"></a>
## 8.5 The architectures of larger networks

When networks grow, the stars are organized into **hierarchical layers**, also called *tiers* (careful: here “layer” means a level of the physical structure, not one of the OSI layers from L07). There are three architectures you need to know.

### Three-tier campus

A **campus** is the network of a large site: a company spread over several buildings, a hospital, a university. The classic design has three layers.

| Layer | What it does | Devices in it |
| --- | --- | --- |
| **Access** | It is where users' devices connect: PCs, phones, printers, access points | Many switches, usually one or more per floor |
| **Distribution** | Brings together the access switches of one area (a building) and applies the rules: which networks exist, who can talk to whom | Layer 3 switches, in pairs |
| **Core** | Connects the distribution layers to each other at very high speed; its only job is to carry traffic, without wasting time | Very powerful Layer 3 switches, in a pair |

Each access switch is connected to **both** distribution switches in its area, and each distribution switch to both core switches: if a cable, a distribution switch, or a core switch fails, there is still another path. (If an access switch fails, only the devices connected to it are cut off.)

### Two-tier campus (*collapsed core*)

At a smaller site, for example one with a single building, a separate core layer would be a waste: there are not several distribution areas to connect to each other. So distribution and core are **merged** into a single pair of switches: this is called a *collapsed core*, because one layer has been folded into the other. The access switches connect directly to this pair. It is the architecture Cisco recommends for small campuses. When there are several buildings, or several distribution areas to connect, it makes sense to move to three tiers.

<a id="f-l08-04"></a>
**Figure 8.4**

![Two campus diagrams. Three-tier: access switches connected to two distribution switches, which are in turn connected to two core switches. Two-tier: access switches connected directly to a pair of switches that acts as both distribution and core.](../figure/L08/F-L08-04.svg)

At the top, the three-tier campus (access, distribution, core); at the bottom, the two-tier campus, with distribution and core merged.

### Data center: spine-leaf

In **data centers**, where hundreds of servers talk to each other all the time, a different architecture is used, with only two layers:

- the **leaf** switches (or *leaves*) are the ones the servers connect to, usually one or two per rack;
- the **spine** switches (or *spines*) connect the leaf switches to each other, like a backbone.

The rules are simple and strict: **every leaf is connected to every spine**; leaf switches do not connect to each other, and neither do spine switches. The result: to go from a server under one leaf to a server under another leaf, you always travel **leaf → spine → leaf**, with the same number of steps and the same predictable delay. And if you need more capacity, you add a spine.

<a id="f-l08-05"></a>
**Figure 8.5**

![Two spine switches at the top and four leaf switches at the bottom, with each leaf connected to both spines. A message between two servers under different leaf switches crosses leaf, spine, and leaf. Adding a spine adds four links.](../figure/L08/F-L08-05.svg)

In a spine-leaf network, every leaf is connected to every spine; between two servers connected to different leaf switches, the path is always leaf, spine, leaf.

How many links do you need? Every leaf to every spine: **links = spines × leaves**. With 2 spines and 4 leaves: **8**.

<a id="q-l08-03"></a>
**Stop and try · Q-L08-03** · *single choice*

In a spine-leaf network, which connection should you **never** find?

- **A.** Leaf 1 – Spine 1
- **B.** Leaf 3 – Spine 2
- **C.** A server connected to Leaf 4
- **D.** Leaf 1 – Leaf 2

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** A normal connection: every leaf goes to every spine.
- **B.** A normal connection, by the same rule.
- **C.** A normal connection: servers connect to the leaves.
- **D.** Correct: leaves do not connect to each other. The path between leaves always goes through a spine.

</details>

<a id="cg-l08-01"></a>
**Guided case · CG-L08-01** · growing a data center

A small data center has 2 spines and 6 leaves.

1. Links between spines and leaves: **____** × **____** = **____**.
2. A third spine is added. The new spine must connect to **____** leaves. The number of links becomes **____**.
3. Between a server under leaf 1 and one under leaf 6, how many switches does the message cross? **____** (which ones: **____**).

<details>
<summary>Feedback</summary>

1. **2** × **6** = **12**.
2. To **all 6** leaves; the number of links becomes **18** (3 × 6).
3. **3** switches: leaf 1, a spine, leaf 6. Always three, whichever pair of leaves you choose: this predictability is what makes the architecture a good fit for data centers.

</details>

---

<a id="l08_6"></a>
## 8.6 Where services live: on-premises or in the cloud

One last distinction, which you will see more and more often:

- **on-premises** (often shortened to *on-prem*): the servers belong to the company and sit on its own site, like Marta's shop software today, on the PC at the back of the office;
- **cloud**: the services run on the servers of an outside provider, are reached over the Internet, and are paid for by usage or by subscription, like the backup service in L06.

Many companies use both: this is called a **hybrid** solution. For the network it makes a big difference: if the services are in the cloud, the Internet connection becomes as important as the internal network. You will see this in Part IX.

<a id="ct-l08-01"></a>
**Your turn · CT-L08-01** · the three-story school

A school has a single building with three floors. Each floor has about 40 network outlets and 4 access points. In the basement is the server room, with the Internet connection. The school wants to be sure that the failure of a single central switch does not stop the whole building.

Propose an architecture (two-tier or three-tier?), say how many switches you would put in each layer and how you would connect them, and draw the diagram.

<details>
<summary>Solution</summary>

A reasonable solution is a **two-tier** campus (*collapsed core*): with a single building, a separate core would not be useful.

- **Access:** on each floor, switches with enough ports for 40 outlets and 4 access points, for example one 48-port switch (or two 24-port switches). In total, three access switches (or six).
- **Distribution and core:** a **pair** of Layer 3 switches in the server room.
- **Connections:** each access switch is connected to **both** switches of the pair; the two switches of the pair are connected to each other and to the router or firewall that leads to the Internet.

If one switch of the pair fails, every floor keeps working through the other one. If an access switch fails, only its floor stops: for this reason, some designs put two on each floor.

If you proposed three tiers, it is not wrong, but it costs more than necessary: a separate core makes sense when there are several buildings or several distribution areas to connect.

</details>

---

<a id="l08_7"></a>
## 8.7 Explain it in your own words

<a id="e-l08-01"></a>
**Explain it in your own words · E-L08-01** · *open answer*

The installer suggests that Marta replace the all-in-one box with a separate router, switch, and access point. Marta asks: “Why three devices, if I have one now?” Answer in 4–6 lines, giving at least two advantages.

<details>
<summary>Criteria and sample answer</summary>

**A good answer** gives at least two of these advantages, explained in a concrete way:

- **more ports and more power** where they are needed (the cameras, the storeroom);
- **one failure does not stop everything**: if the access point breaks, the wired PCs keep working;
- **more control**: rules, separate networks, good Wi-Fi coverage in the storeroom;
- **you replace one piece at a time** as the garage grows.

**Example:** “Right now a single box does everything, and if it fails, you stop working. With three separate devices, each one does its own job better: the switch will have the ports for the cameras, and the access point will cover the storeroom too. And if one breaks, the others carry on: the wired PCs work even without Wi-Fi. When the garage grows, we will replace only the piece that is no longer enough.”

</details>

---

<a id="l08_r2"></a>
## Summary

- In business networks each job has its own device: **switch**, **Layer 3 switch**, **router**, **access point**, **wireless controller**, **firewall**, **server**. The most important ones come **in pairs**.
- A **firewall** allows or blocks traffic based on rules; an **NGFW** also recognizes applications.
- A **wireless controller** manages many access points from a single place.
- Diagrams use **standard symbols**. A **physical diagram** shows devices and cables; a **logical diagram** shows networks and addresses.
- Topologies: **star** (the most common), **extended star**, full or partial **mesh**, **point-to-point**. Full mesh: **n × (n − 1) ÷ 2** links.
- **Three-tier campus:** access, distribution, core. **Two-tier** (*collapsed core*): distribution and core merged.
- **Spine-leaf:** every leaf connected to every spine, no leaf–leaf or spine–spine links; between different leaves the path is always leaf–spine–leaf; links = **spines × leaves**.
- **On-premises** = servers on the company's own site; **cloud** = services from a provider over the Internet; often **hybrid**.

---

<a id="l08_v"></a>
## 8.8 Lesson quiz

Ten questions; the last three review L03, L06, and L07. Write down how sure you are, then check in section 8.9.

<a id="v-l08-01"></a>
### V-L08-01 · matching

Match each device with its job.

| Device | Job |
| --- | --- |
| 1. Firewall | a. Manages many access points from a single place |
| 2. Wireless controller | b. Connects different networks and chooses the path |
| 3. Router | c. Blocks or allows traffic based on rules |
| 4. Switch | d. Delivers frames to the right port in the local network |

<a id="v-l08-02"></a>
### V-L08-02 · calculation

How many links do you need for a full mesh of **5** routers? And for a spine-leaf network with **4** spines and **10** leaves?

<a id="v-l08-03"></a>
### V-L08-03 · single choice

In a three-tier campus, which layer do the users' PCs connect to?

- **A.** Core
- **B.** Distribution
- **C.** Access
- **D.** Spine

<a id="v-l08-04"></a>
### V-L08-04 · true or false, with reasons

“In a star topology, if one PC's cable breaks, the whole network stops.”

<a id="v-l08-05"></a>
### V-L08-05 · find the mistake

A designer describes their data center: “Spine-leaf architecture: 2 spines and 6 leaves. Each leaf is connected to one spine; to be safe, I also connected the leaves to each other, in pairs”. Find the two mistakes.

<a id="v-l08-06"></a>
### V-L08-06 · scenario

A company has three buildings in an industrial park, each with four floors of offices. Two-tier or three-tier architecture? Give your reasons in two lines.

<a id="v-l08-07"></a>
### V-L08-07 · multiple choice (more than one correct answer)

Which of these items are typical of a **logical diagram** rather than a physical diagram? Select all the correct answers.

- **A.** The addresses of the networks.
- **B.** Which rack the switch is in.
- **C.** Where the boundaries between one network and another lie.
- **D.** The color and length of the cables.

<a id="v-l08-08"></a>
### V-L08-08 · review L07 · single choice

A Layer 3 switch has this name because:

- **A.** it is on the third floor of the building;
- **B.** besides forwarding frames, it can route packets between different networks;
- **C.** it has three ports;
- **D.** it is the third switch in the chain.

<a id="v-l08-09"></a>
### V-L08-09 · review L06 · scenario

The access switches of a campus have 1 Gbit/s ports for the PCs. Why, in your opinion, are the links between access and distribution often 10 Gbit/s?

<a id="v-l08-10"></a>
### V-L08-10 · review L03 · single choice

Marta's shop software is currently installed on a PC at the back of the office. How would you describe where it runs and what kind of device it runs on, using the vocabulary of this lesson and of L03?

- **A.** Cloud, a host acting as a client.
- **B.** On-premises, a host acting as a server.
- **C.** Cloud, a network device.
- **D.** On-premises, a network device.

---

<a id="l08_s"></a>
## 8.9 Explained solutions

<a id="s-v-l08-01"></a>
### Solution V-L08-01

**1–c, 2–a, 3–b, 4–d.**

<a id="s-v-l08-02"></a>
### Solution V-L08-02

- Full mesh of 5: 5 × 4 ÷ 2 = **10**.
- Spine-leaf: 4 × 10 = **40**.

<a id="s-v-l08-03"></a>
### Solution V-L08-03

**Correct answer: C.**

- **A.** The core connects the distribution layers and only has to carry traffic: no users here.
- **B.** The distribution layer brings together the access switches.
- **C.** Correct: the access layer is where users connect.
- **D.** Spine is a layer of the spine-leaf architecture, not of the three-tier campus. And even there, users and servers connect to the leaves, not to the spines.

<a id="s-v-l08-04"></a>
### Solution V-L08-04

**False.** In a star, each device has **its own** cable to the center: if that cable breaks, only that device stops. The whole network stops if the **center**, that is, the switch, fails.

<a id="s-v-l08-05"></a>
### Solution V-L08-05

1. Each leaf must be connected to **every** spine, not to just one: you need 2 × 6 = 12 links.
2. Leaves do **not** connect to each other: the path between leaves always goes through a spine. Leaf–leaf pairs break the rule and make the paths different from one another.

<a id="s-v-l08-06"></a>
### Solution V-L08-06

**Three-tier** is the natural choice: each building has its own distribution pair for its four floors, and a core connects the three buildings. A two-tier solution with a single central pair for three buildings is possible, but that pair would receive the links from every floor of every building: harder to manage and harder to grow.

<a id="s-v-l08-07"></a>
### Solution V-L08-07

**Correct answers: A, C.**

- **A.** Correct: networks and their addresses are logical information.
- **B.** This is physical information: where the device is.
- **C.** Correct: the boundaries between networks are logical (routers draw them).
- **D.** This is physical information.

<a id="s-v-l08-08"></a>
### Solution V-L08-08

**Correct answer: B.**

- **A.** “Layer” here refers to the OSI model, not to the floors of a building.
- **B.** Correct: it also works at Layer 3, the layer of IP addresses and networks.
- **C.** The number of ports has nothing to do with it.
- **D.** Neither does its position in the chain.

Reread [7.5 in L07](L07_protocolli_e_livelli.md#l07_5).

<a id="s-v-l08-09"></a>
### Solution V-L08-09

Because that link carries the traffic of **all** the PCs on the access switch, perhaps 48 of them. If it ran at 1 Gbit/s like the individual ports, it would become the **bottleneck** from L06 as soon as a few PCs were busy at the same time. Reread [6.7 in L06](L06_velocita_e_misure.md#l06_7).

<a id="s-v-l08-10"></a>
### Solution V-L08-10

**Correct answer: B.**

- **A.** The shop software is on-premises, not in the cloud; and the PC that hosts it answers requests, so it acts as a server.
- **B.** Correct.
- **C.** It is not in the cloud, and a PC is not a network device.
- **D.** It is on-premises, but a PC that hosts the shop software is a host.

Reread [3.3 in L03](L03_che_cos_e_una_rete.md#l03_3).

---

<a id="l08_k"></a>
## 8.10 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L08-01 | What does a firewall do? And an NGFW? | It blocks or allows traffic based on rules; an NGFW also recognizes applications |
| K-L08-02 | What is a wireless controller for? | Managing many access points from a single place |
| K-L08-03 | Physical diagram and logical diagram: what is the difference? | Physical: devices, cables, ports, places. Logical: networks, addresses, boundaries |
| K-L08-04 | The most common topology in LANs? | Star (and extended star) |
| K-L08-05 | How many links in a full mesh of n devices? | n × (n − 1) ÷ 2 |
| K-L08-06 | The three layers of a campus? | Access, distribution, core |
| K-L08-07 | What is a collapsed core? | A two-tier campus: distribution and core merged |
| K-L08-08 | The rules of spine-leaf? | Every leaf to every spine; no leaf–leaf or spine–spine links; between different leaves, the path is leaf–spine–leaf |
| K-L08-09 | On-premises and cloud? | Servers on the company's own site; services from a provider over the Internet |

---

<a id="l08_f"></a>
## Lesson sources

- Cisco, *Campus LAN and Wireless LAN Solution Design Guide* (Cisco Validated Design, updated May 4, 2020): three-tier and *collapsed core* architectures.
- Cisco, *Borderless Campus 1.0 Design Guide*, chapter *Campus Models*: when to choose two or three tiers. <https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Campus/Borderless_Campus_Network_1-0/Borderless_Campus_1-0_Design_Guide/BN_Campus_Models.html>.
- Cisco, *Cisco Massively Scalable Data Center Network Fabric Design and Operation White Paper* (October 20, 2026): every leaf connected to every spine; *Cisco Data Center Spine-and-Leaf Architecture: Design Overview*, other spine-leaf rules: → source not yet confirmed.
- Cisco, *Network Topology Icons*: the standard symbols.
- Cisco, official exam topics for 200-301 v2.0.

The garage, the school, and the data center in the examples are fictional.

---

[← Lesson 7 · Shared rules: protocols and layers](L07_protocolli_e_livelli.md) · [Contents](../README.md#contents) · [Lesson 9 · Copper: signals, cables, and connectors →](L09_rame.md)
