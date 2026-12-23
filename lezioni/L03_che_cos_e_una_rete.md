<a id="l03"></a>
# Lesson 3 · What a network is

*Part I · The language of machines*

| | |
| --- | --- |
| **Time** | About an hour and a half. If you need a break, the right place is after section 3.4. |
| **You need** | Your study log. For the activity in section 3.7, a few minutes to walk around your home and count devices. |
| **Before this lesson** | [L01 How to use this book](L01_come_usare_il_libro.md). It helps to have tried `ping` in [L02](L02_il_tuo_laboratorio.md), but it is not essential. |
| **CCNA v2.0 exam** | No direct objective: this is the basic vocabulary you will use in every domain. |

**By the end of this lesson, you will be able to:**

1. say what a network is and name its four ingredients;
2. tell a **host** from a network device, and a **client** from a **server**;
3. explain what travels on a network: **messages** split into pieces, each with a sender and a recipient;
4. tell apart a **LAN**, a **WAN**, and the **Internet**, with an example of your own;
5. decide whether a network problem is “near” or “far”, the first step in any diagnosis.

---

<a id="l03_1"></a>
## 3.1 Today's problem: printing the estimate

On Monday morning Marta opens the garage, turns on her computer, and prints an estimate for a customer. On the other side of the room, the printer wakes up and gets to work.

It seems like nothing special. But think about it for a moment. How did the computer “find” that particular printer, and not her coworker's PC? What language did they speak? And if the printer had been at another site, twenty kilometers away, would anything have changed?

Remember the three problems Marta told you about in L01? The estimate that sometimes doesn't print, the slow shop software, the video call that freezes. Before you look for the causes, you need a vocabulary to describe them. That is what we will build today.

<a id="l03_p"></a>
### Take a guess

<a id="p-l03-01"></a>
**Take a guess · P-L03-01** · *prediction*

Marta prints the estimate. The PC and the printer are both connected to the office network, the PC with a cable and the printer over Wi-Fi. What path does the message take?

- **A.** It goes straight from the PC to the printer, without passing through any other device.
- **B.** It goes out to the Internet, reaches a server, and comes back to the printer.
- **C.** It passes through a device in the office that connects the other devices to each other.
- **D.** It doesn't travel: the printer regularly reads the PC's disk.

<a id="p-l03-02"></a>
**Take a guess · P-L03-02** · *prediction*

What is the Internet?

- **A.** A huge central computer, run by a few big companies.
- **B.** A network of networks: many networks with different owners, connected to each other.
- **C.** The Wi-Fi signal that comes from the modem.
- **D.** The program you use to open websites, such as Chrome or Firefox.

The answers will come in sections 3.5 and 3.6.

<a id="l03_r"></a>
### What you need to know already

<a id="r-l03-01"></a>
**Quick check · R-L03-01**

In L02 you looked up your IP address. What is it for, in simple words?

<details>
<summary>Feedback</summary>

It is like a **house number**: it lets other devices find yours on the network. If you didn't remember, that's fine: we come back to it in this lesson. If you haven't done L02 yet, read [2.4](L02_il_tuo_laboratorio.md#l02_4).

</details>

<a id="r-l03-02"></a>
**Quick check · R-L03-02**

Before opening a feedback box, did you write down your answer and how sure you were?

<details>
<summary>Feedback</summary>

If so, good. If not, start now: it is the most important habit in this book. Your predictions for P-L03-01 and P-L03-02 are useful even if they are wrong, as long as you **wrote them down**. Reread [1.4 in L01](L01_come_usare_il_libro.md#l01_4).

</details>

---

<a id="l03_2"></a>
## 3.2 Four ingredients

A **network** is a set of devices that exchange **messages** over **links**, following shared **rules**.

Every word in this definition matters. Let's take them one at a time.

| Ingredient | What it is | At Rossi's Garage |
| --- | --- | --- |
| **Devices** (or *nodes*) | The equipment connected to the network: the devices that use it and the ones that make it work | The three PCs, the printer, Marta's phone, the provider's little box |
| **Links** | The medium the messages travel over: a copper cable, an optical fiber, radio waves | The PCs' cables, the printer's Wi-Fi, the provider's line |
| **Messages** | What the devices exchange: a document to print, a web page, a voice on a video call | The estimate, the screens of the shop software |
| **Rules** (*protocols*) | The agreements on how a message is written, addressed, and delivered | You can't see them, but they are there: without them, the PC and the printer would not understand each other |

<a id="f-l03-01"></a>
**Figure 3.1**

![Diagram of the office with PCs, a printer, a smartphone, and the provider's box connected by cables and Wi-Fi; an envelope travels along a cable; a small booklet stands for the shared rules.](../figure/L03/F-L03-01.svg)

A network in miniature: devices, links, messages, and rules.

A network can be tiny, like two computers connected by a cable. Or it can be enormous, like the network of a bank with a thousand branches. The ingredients are always these four.

> **Under the hood · Why “protocol”?** The word comes from diplomacy: protocol is the set of rules about who speaks first, how people greet each other, and how a meeting ends. Devices need agreements of this kind too: who starts, in what format, what to do if a message gets lost. We will spend all of lesson L07 on protocols.

<a id="q-l03-01"></a>
**Stop and try · Q-L03-01** · *single choice*

Two PCs are connected by a working cable, but they use incompatible communication rules. Do they exchange messages?

- **A.** Yes: the cable is enough.
- **B.** Yes, but only if they come from the same manufacturer.
- **C.** No, because two PCs on their own never form a network.
- **D.** No: without shared rules they can't understand each other, even though the link is there.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The cable carries signals, but signals also have to be interpreted: that takes shared rules.
- **B.** The brand is not enough: with incompatible rules, even two PCs from the same manufacturer can't understand each other. And almost all the rules are public standards, precisely so that equipment from different brands can communicate.
- **C.** Two PCs that are connected and share the same rules are already a network, the smallest one possible.
- **D.** Correct: links and rules are two separate ingredients, and you need both.

</details>

---

<a id="l03_3"></a>
## 3.3 Who uses the network and who makes it work

Not all devices play the same role. We can divide them into two families.

- **Hosts** (or *end devices*) are the ones **that use** the network. They produce and receive messages on someone's behalf. Examples: PCs, laptops, smartphones, printers, cameras, the shop server.
- **Network devices** (or *intermediary devices*) are the ones **that make the network work**. They don't produce the estimate or print it: they take it and forward it toward its destination. Examples: switches, routers, access points.

Here is an easy way to remember it: a host is a **sender** or a **recipient**; a network device is a **mail carrier**.

<a id="l03_3_1"></a>
### 3.3.1 Clients and servers

There is another distinction among hosts. It is about the **role** each one plays in a conversation.

- The **client** is the one that **asks for** a service: “print this for me”, “send me the supplier's page”, “give me the storeroom data”.
- The **server** is the one that **provides** the service and responds: the printer that prints, the supplier's website that sends the page, the shop software's computer that sends the data.

Be careful: client and server are **roles**, not types of equipment. An ordinary PC that shares a folder with coworkers acts as a server for that folder; at the same moment, while Marta browses the web, it acts as a client to a website. There are also computers designed specifically to be servers, sturdier and always on, but the principle is the same: **the server is the one that responds**.

<a id="f-l03-02"></a>
**Figure 3.2**

![Marta's PC asks the supplier's website for a page, so it acts as a client; at the same moment it responds to a coworker who is opening one of its shared folders, so it acts as a server.](../figure/L03/F-L03-02.svg)

The same PC can be a client to the supplier's website and a server for the shared folder.

<a id="q-l03-02"></a>
**Stop and try · Q-L03-02** · *multiple choice (more than one correct answer)*

Which of these are **hosts**? Select all the correct answers.

- **A.** The office printer.
- **B.** Marta's smartphone.
- **C.** The switch the PCs are connected to.
- **D.** The parking lot camera connected to the network.
- **E.** The router that connects the office to the Internet.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct: it receives documents and prints them, so it is a recipient.
- **B.** Correct: a person uses it to browse, chat, and make calls.
- **C.** The switch doesn't produce or consume these messages: it forwards them. It is a network device.
- **D.** Correct: it produces video and sends it to whoever is watching. Many people are surprised, but a camera, a thermostat, or a smart TV is a host too.
- **E.** The router forwards messages between different networks: it is a network device.

</details>

<a id="q-l03-03"></a>
**Stop and try · Q-L03-03** · *single choice*

From her PC, Marta opens the shop software, which is installed on another of the three office PCs, the one at the back of the room. In this conversation, which one acts as the server?

- **A.** Marta's PC.
- **B.** The computer with the shop software.
- **C.** The router.
- **D.** Neither: they are two identical PCs, so they are equals.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** Marta's PC **asks for** the data: it is the client.
- **B.** Correct: the computer with the shop software **responds** with the data.
- **C.** The router is not part of the conversation as a sender or a recipient: at most, it forwards the messages, and if the two computers are on the same local network, it isn't needed at all.
- **D.** It doesn't matter that the two machines are identical: the roles depend on who asks and who responds.

</details>

---

<a id="l03_4"></a>
## 3.4 What travels: messages in pieces, each with its own address

Marta's estimate is a document of a few hundred kilobytes (thousands of bytes: you will see what a byte is in L04). It doesn't travel as a single block: it is split into many **pieces**, and each piece travels on its own. Like an envelope, each one carries at least two pieces of information: **who is sending it** and **who it is for**. When they arrive, the pieces are put back together in the right order.

Why split it up? For three good reasons.

1. **Sharing.** If the estimate took up the cable all in one go, nobody else could use it until the estimate was done. When messages are split into pieces, they can take turns on the cable: Marta's estimate, her coworker's web page, the music in the storeroom.
2. **Errors.** If a piece gets damaged on the way, only that piece has to be sent again, not the whole document.
3. **Different paths.** On a large network, different pieces can take different paths and still reach their destination.

In this book we will call these pieces **packets**, as a general name. Later you will discover that they have a specific name at each layer of the network (frame, packet, segment): we will see this in L07.

<a id="f-l03-03"></a>
**Figure 3.3**

![The estimate is split into five packets, each with a sender, a recipient, and a sequence number; the packets travel mixed with those from another PC, and the printer puts them back in order.](../figure/L03/F-L03-03.svg)

The estimate is split into packets; each one carries a sender and a recipient; on arrival, the packets are put back in order. To keep it simple, there are only five packets here: in reality there would be hundreds.

<a id="q-l03-04"></a>
**Stop and try · Q-L03-04** · *single choice*

While the estimate is being sent, one of the packets gets damaged. What normally happens?

- **A.** Only the damaged packet is sent again.
- **B.** The whole estimate is sent again from the beginning.
- **C.** The printer prints the estimate with a gap in it.
- **D.** The cable stops working until someone reconnects it.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: this is one of the advantages of splitting a message into pieces. In L22 you will see how the missing piece is noticed and sent again.
- **B.** This is exactly what splitting into packets avoids.
- **C.** For a document, the rules say that missing pieces must be recovered before it is delivered. On a video call, however, a lost piece is sometimes just skipped: a split second of missing voice is better than a delay. We will come back to this in L22.
- **D.** A damaged packet does not block the link.

</details>

> **Break.** If you need one, stop here. When you come back, first try to answer out loud: what are the four ingredients of a network? What is the difference between a client and a server?

---

<a id="l03_5"></a>
## 3.5 The devices that make the network work

Now we can answer **P-L03-01**: the answer is **C**. The message passes through a device in the office that connects the other devices to each other. In Marta's case, it is the provider's box, which contains several devices in one, as we will see shortly. The PC is connected by cable and the printer over Wi-Fi: the two are not directly connected (**A**), so something in between has to pass the message along. There is no need to go out to the Internet (**B**), because the PC and the printer are on the same network. And the printer doesn't go and “read” the PC (**D**): it is the PC that sends the document, like a letter.

Let's meet the three main devices. For now, all you need is their **job**; you will see how they do it in Part II.

| Device | Job | Comparison |
| --- | --- | --- |
| **Switch** | Uses cables to connect the devices of the same local network, and usually delivers each message only to the device it is meant for (you will see the exceptions in L12) | An office's internal phone switchboard |
| **Access point** | Lets wireless devices join the local network: it connects the Wi-Fi to the wired network. On the radio side, though, all the wireless devices share the same channel | The service window for people who can't come in through the main door |
| **Router** | Connects **different networks** to each other and chooses the path to reach a distant network | The post office that sorts mail for other cities |

And the provider's box? In homes and small offices, it is almost always an **all-in-one device**. It contains a small switch (the cable ports on the back), an access point (the Wi-Fi), a router (the connection between the home network and the provider's network), and a **modem**, which adapts the signals to the telephone line or the fiber (with fiber, this part is sometimes a separate box). In everyday language people call it a “router” or a “modem”, but now you know that it does four jobs. In companies, these jobs are almost always done by separate devices: you will see this in L08.

<a id="f-l03-04"></a>
**Figure 3.4**

![A see-through view of a home modem-router: it contains a switch for the cables, an access point for the Wi-Fi, a router that connects the home network to the provider's network, and a modem for the line.](../figure/L03/F-L03-04.svg)

The “home router” is really four devices in one: switch, access point, router, and modem.

<a id="q-l03-05"></a>
**Stop and try · Q-L03-05** · *single choice*

Which device do you need to connect the office network to the provider's network, that is, **two different networks**?

- **A.** The switch.
- **B.** The access point.
- **C.** The router.
- **D.** The printer.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The switch connects devices on the **same** local network.
- **B.** The access point brings Wi-Fi devices onto the local network: it, too, works inside a single network.
- **C.** Correct: connecting different networks and choosing the path is the router's job.
- **D.** The printer is a host: it uses the network, it doesn't connect it to others.

</details>

---

<a id="l03_6"></a>
## 3.6 LAN, WAN, and the Internet

Networks also differ in their **size** and in **who owns them**.

- **LAN** (*Local Area Network*): covers a limited area, such as a home, an office, a floor, or a warehouse. It usually **belongs to the people who use it**: Marta decides what to connect to it and how to configure it. The links are fast and the delays are tiny.
- **WAN** (*Wide Area Network*): connects **distant places**, for example two sites of a company in different cities. It almost always uses lines that the company rents from a **service provider** (*provider* for short): running your own cable from one city to another costs too much for almost all companies.
- **Internet**: this is the answer to **P-L03-02**, which is **B**. It is a **network of networks**: millions of networks with different owners (homes, companies, universities, service providers), connected to each other and all following the same rules. It is not a central computer (**A**): nobody owns all of it. It is not Wi-Fi (**C**): Wi-Fi is just the way your phone gets onto your home network, which in turn is connected to the Internet. And it is not the browser (**D**): the browser is a program that uses the Internet, just as a telephone uses the telephone network.

<a id="f-l03-05"></a>
**Figure 3.5**

![The garage's local network is connected to the second site by a wide area link, and to the Internet, shown as many different networks connected together. Three messages reach the printer, the second site, and the supplier's website respectively.](../figure/L03/F-L03-05.svg)

Three trips of different lengths: from the PC to the printer (LAN), to a possible second site (WAN), and to the supplier's website (Internet).

<a id="es-l03-01"></a>
**Worked example · ES-L03-01** · where each message travels

Let's take four activities at the garage and ask how far the message goes. A technician does this by instinct: it tells you **where to look** when something goes wrong.

| Activity | From → to | What it crosses | Reasoning |
| --- | --- | --- | --- |
| Printing the estimate | Marta's PC → printer | Only the **LAN** | Both are in the office, on Marta's network |
| Opening the shop software on the PC at the back of the office | PC → shop software PC | Only the **LAN** | The server is in the building |
| *If Marta opened a second site one day:* checking its storeroom | PC → server at the second site | LAN, **WAN**, LAN | The message leaves the office, but on a private line to a place that belongs to the company |
| Ordering a part on the supplier's website | PC → supplier's server | LAN, **Internet** | The server belongs to another organization and is reached through the Internet |

**How to think it through:** first ask **where the destination is** (same room? same company? another organization?), then which networks the message has to cross to reach it.

> **In the real world.** Many small companies don't have a true private WAN: they connect their sites **through the Internet**, protecting the messages with a kind of encrypted tunnel, a VPN. For the users, the result is similar. You will see VPNs in L59.

<a id="cg-l03-01"></a>
**Guided case · CG-L03-01** · the shop software moves

Marta is thinking about moving the shop software from the PC at the back of the office to a “cloud” service, that is, to a server that belongs to another company and is reached over the Internet. Complete the reasoning.

1. Before, the message from the PC to the shop software crossed only the **____**.
2. Now the destination belongs to **____** organization.
3. So the message crosses the LAN and then **____**.
4. If the provider's line fails one day, the printer **____** (works / doesn't work) and the shop software **____** (works / doesn't work).

<details>
<summary>Feedback</summary>

1. **LAN**.
2. **Another** organization.
3. **The Internet**.
4. The printer **works**: the trip to it stays inside the LAN. The shop software **doesn't work**: you need the Internet to reach it.

You will often use this kind of reasoning: when things stop working, ask yourself which stretch of the path the affected services have **in common**.

</details>

<a id="ct-l03-01"></a>
**Your turn · CT-L03-01** · the public library

A public library has ten PCs for visitors, a printer, a computer with the book catalog, and Wi-Fi for visitors. The other libraries in the province can also search the catalog, over a dedicated line. The visitors' PCs are used mostly to browse the web.

For each activity, say what the message crosses (LAN, WAN, Internet), which device is the client, and which is the server: (a) a visitor prints from one of the PCs; (b) a librarian at another library looks up a book in the catalog; (c) a teenager watches a video on their phone.

<details>
<summary>Solution</summary>

- **(a)** Only the **LAN**. Client: the PC the visitor is using; server: the printer.
- **(b)** The other library's LAN, the **WAN** (the dedicated line), this library's LAN. Client: the librarian's PC; server: the catalog computer.
- **(c)** The LAN (over Wi-Fi, so through an access point) and then the **Internet**. Client: the phone; server: the video site's server.

If you wrote “Wi-Fi” instead of “LAN” in (c), here is the correction: Wi-Fi is the **link** the phone uses to get onto the LAN. A LAN without cables is also called a **WLAN** (*Wireless LAN*), but it is still a LAN.

</details>

---

<a id="l03_7"></a>
## 3.7 Near or far: the first step in any diagnosis

Let's go back to Marta's problems. With today's vocabulary, you can already sort them out.

| Problem | Where the destination is | Where to look first |
| --- | --- | --- |
| The estimate sometimes doesn't print | On the LAN | Inside the office: printer, Wi-Fi, provider's box |
| The shop software is slow | On the LAN (PC at the back of the office) | Inside the office: the shop software's computer or the local network |
| The video call freezes | On the Internet | Outside as well: the provider's line, the Internet, the video call service |

We haven't solved anything yet, but we have already understood something important: the three problems **don't necessarily have the same cause**. The cousin who says “just buy a new router” is thinking about only one part of the path.

> **Common mistake · Confusing “the Wi-Fi” with “the Internet”.** “The Internet isn't working” and “the Wi-Fi isn't working” are different problems. If your phone is connected to the Wi-Fi but websites don't open, the wireless link is there: the problem is probably farther along, in the modem-router or out toward the Internet. If instead your phone can't connect to the Wi-Fi at all, the problem is on the LAN. In L02 you already saw how to tell the two cases apart: one ping to the gateway and one to a website.

<a id="a-l03-01"></a>
**Activity · A-L03-01** · an inventory of your network

1. Walk around your home (or your office, if you have permission) and write down in your study log **all** the devices connected to the network: don't forget TVs, game consoles, printers, voice assistants, cameras, and smart bulbs.
2. For each one, write: host or network device? Cable or Wi-Fi?
3. Draw a simple diagram: the modem-router in the center and the devices around it, with solid lines for cables and wavy lines for Wi-Fi.
4. Keep the diagram: you will redraw it in L08, and you can add the addresses after L13.

<details>
<summary>What to expect</summary>

Many people find that they have more connected devices than they thought: in an ordinary home, it is easy to have more than ten. Almost all of them are **hosts**; usually the only network device is the modem-router, which, as you have seen, contains four. If you have a Wi-Fi extender or a switch for the TV, those are network devices too.

If you want to check, many modem-routers have an app or a page that lists the connected devices. Just look at it, without changing any settings.

</details>

---

<a id="l03_8"></a>
## 3.8 Explain it in your own words

<a id="e-l03-01"></a>
**Explain it in your own words · E-L03-01** · *open answer*

Marta's cousin insists: “The problem is the router, period.” In 4–6 lines, without technical jargon, explain to him why the garage's three problems could have different causes. Use at least three of these words: LAN, Internet, host, server, router.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- separates the problems whose destination is **inside** the office (printing, shop software) from the one whose destination is **outside** (video call);
- uses at least three of the listed terms **with the right meaning**;
- concludes that replacing a single device might not fix everything.

**Example:** “The printer and the computer with the shop software are on our LAN: to reach them, messages never even leave the office, so the router that connects us to the Internet has little to do with it. The video call, on the other hand, goes over the Internet to the service's server: there, the router and the provider's line really do matter. So a new router might help the video call, but it won't necessarily fix the printing. Before we buy anything, let's find out where the path breaks.”

</details>

---

<a id="l03_r2"></a>
## Summary

- A **network** has four ingredients: **devices**, **links**, **messages**, and **rules** (protocols).
- **Hosts** use the network (PCs, phones, printers, cameras, servers); **network devices** make it work (switches, access points, routers).
- **Client** and **server** are roles: the client asks, the server responds. The same device can play both roles.
- Messages travel split into **packets**, each with a **sender** and a **recipient**: this way the link is shared, and only what gets lost is sent again.
- **Switch**: connects the devices of a local network. **Access point**: brings Wi-Fi devices onto the network. **Router**: connects different networks.
- The modem-router at home is four devices in one: switch, access point, router, and modem.
- **LAN**: a local network, your own. **WAN**: connects distant places, over a service provider's lines. **Internet**: a network of networks that no single person or company owns.
- When you face a problem, first ask **where the destination is** and which parts of the path the message crosses.

---

<a id="l03_v"></a>
## 3.9 Lesson quiz

Ten questions; the last three review L01 and L02. Answer them all, note how sure you are, then check your answers in section 3.10.

<a id="v-l03-01"></a>
### V-L03-01 · single choice

Which of these lists contains the four ingredients of a network?

- **A.** Computers, cables, Internet, Wi-Fi.
- **B.** Clients, servers, routers, switches.
- **C.** LAN, WAN, Internet, VPN.
- **D.** Devices, links, messages, rules.

<a id="v-l03-02"></a>
### V-L03-02 · true or false, with reasons

“A server is always a special computer, different from the PCs we use every day.”

<a id="v-l03-03"></a>
### V-L03-03 · matching

Match each device to its job.

| Device | Job |
| --- | --- |
| 1. Switch | a. Connects different networks and chooses the path |
| 2. Access point | b. Adapts the signal to the provider's line |
| 3. Router | c. Uses cables to connect the devices of a local network |
| 4. Modem | d. Brings wireless devices onto the local network |

<a id="v-l03-04"></a>
### V-L03-04 · scenario

A dentist has two offices in two nearby towns. Each office has three PCs and a printer. The patient records are stored on a computer in the first office and are also used by the second office, over a dedicated line from a service provider. Say: (a) how many LANs there are; (b) what type of network connects the two offices; (c) which device acts as the server when the receptionist at the second office opens a record.

<a id="v-l03-05"></a>
### V-L03-05 · single choice

Why are messages split into packets? Choose the reason that is **wrong**.

- **A.** So that several devices can take turns using the same link.
- **B.** So that, if a piece gets damaged, only that piece needs to be sent again.
- **C.** Because a whole message could not contain the recipient's address.
- **D.** Because on a large network the pieces can follow different paths.

<a id="v-l03-06"></a>
### V-L03-06 · find the mistake

A coworker writes in the office documentation: “Company network: our WAN is made up of the 12 office PCs, the printer, and the Wi-Fi, all on the same floor.” Where is the mistake?

<a id="v-l03-07"></a>
### V-L03-07 · scenario

At home, your phone shows that it is connected to the Wi-Fi, with full bars, but no website opens. The desktop PC, connected by cable to the same modem-router, has the same problem. Which part of the path do you check first, and why?

<a id="v-l03-08"></a>
### V-L03-08 · review L02 · single choice

What does a successful ping to `127.0.0.1` prove?

- **A.** That the computer is connected to the Internet.
- **B.** That the gateway works.
- **C.** That the computer's network software works.
- **D.** That the Wi-Fi is on.

<a id="v-l03-09"></a>
### V-L03-09 · review L02 · single choice

Where do you run tests that **change** a network's configuration?

- **A.** In the Packet Tracer simulator.
- **B.** On your home network, in the evening.
- **C.** On the office network, if the boss agrees.
- **D.** Nowhere: in this book you don't configure anything.

<a id="v-l03-10"></a>
### V-L03-10 · review L01 · open answer

You finished this lesson today. According to the box system from L01, when will you review its cards for the first time? And what do you do if you struggle with a card after a week?

---

<a id="l03_s"></a>
## 3.10 Explained solutions

<a id="s-v-l03-01"></a>
### Solution V-L03-01

**Correct answer: D.**

- **A.** It mixes examples of devices (computers), examples of links (cables, Wi-Fi), and one particular network (the Internet).
- **B.** Clients and servers are roles that devices play, and routers and switches are network devices: the list covers only one ingredient, devices.
- **C.** These are types of network, not ingredients.
- **D.** Correct.

<a id="s-v-l03-02"></a>
### Solution V-L03-02

**False.** Server is a **role**: whatever responds to requests is a server. An ordinary PC that shares a folder acts as a server. There are computers built specifically to be servers, sturdier and always on, but that is not what makes them servers. Reread [3.3.1](#l03_3_1).

<a id="s-v-l03-03"></a>
### Solution V-L03-03

**1–c, 2–d, 3–a, 4–b.** If you mixed up the switch and the router, remember: the switch works **inside** a local network, the router **between** different networks.

<a id="s-v-l03-04"></a>
### Solution V-L03-04

- **(a)** **Two** LANs, one per office.
- **(b)** A **WAN**: it connects two distant places using a service provider's line.
- **(c)** The **computer with the patient records** in the first office: it responds to the request. The receptionist's PC is the client.

<a id="s-v-l03-05"></a>
### Solution V-L03-05

**Correct answer: C.** This is the wrong reason.

- **A.** A true reason: sharing the link.
- **B.** A true reason: only the lost piece is sent again.
- **C.** Correct, because this is the false reason: nothing prevents you from putting an address on a whole message. Each packet carries the address precisely because it travels on its own.
- **D.** A true reason: on large networks the pieces can follow different paths.

<a id="s-v-l03-06"></a>
### Solution V-L03-06

What the coworker describes is a **LAN**, not a WAN: all the devices are in the same place, on one floor, on a network that belongs to the company. A WAN connects **distant** places. There is a second, smaller mistake: Wi-Fi is not a device on the network, it is a way of connecting to it; the device is the access point.

<a id="s-v-l03-07"></a>
### Solution V-L03-07

Look **from the modem-router onward**: in the modem-router itself or on the provider's line. The reason: two different devices, one on Wi-Fi and one on a cable, have the same problem. The part of the path they have **in common** is the modem-router and whatever comes after it. Besides, the phone is connected to the Wi-Fi, so the wireless link is there. A ping to the gateway (L02) would help you tell whether the fault is in the modem-router or farther along.

<a id="s-v-l03-08"></a>
### Solution V-L03-08

**Correct answer: C.**

- **A.** A ping to the loopback address never leaves the computer: it tells you nothing about the Internet.
- **B.** The gateway is not involved.
- **C.** Correct.
- **D.** It works even with the Wi-Fi turned off.

If you got stuck, reread [2.5 in L02](L02_il_tuo_laboratorio.md#l02_5).

<a id="s-v-l03-09"></a>
### Solution V-L03-09

**Correct answer: A.**

- **A.** Correct: in the simulator you can make mistakes without doing any damage.
- **B.** Even in the evening, someone needs the home network, and a mistake can leave you without the Internet.
- **C.** Even with permission, you do your first tests in the simulator: on a real network you apply only what you have already tried.
- **D.** You will configure a great deal, but in the simulator.

<a id="s-v-l03-10"></a>
### Solution V-L03-10

New cards start in the “**tomorrow**” box: you review them for the first time tomorrow. If you struggle with a card, even after a week, it **goes back to the first box** and starts again. This is not a punishment: the system is making you review more often exactly what you need. Reread [1.6 in L01](L01_come_usare_il_libro.md#l01_6).

---

<a id="l03_k"></a>
## 3.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L03-01 | What are the four ingredients of a network? | Devices, links, messages, rules (protocols) |
| K-L03-02 | What is the difference between a host and a network device? | A host uses the network (sender or recipient); a network device makes it work (it forwards) |
| K-L03-03 | Are client and server types of computer? | No, they are roles: the client asks, the server responds |
| K-L03-04 | Why do messages travel in packets? | To share the link, to resend only the lost pieces, and to be able to take different paths |
| K-L03-05 | What is the switch's job? And the router's? | Switch: connects the devices of a local network. Router: connects different networks |
| K-L03-06 | Which four devices does a home modem-router contain? | Switch, access point, router, modem |
| K-L03-07 | LAN, WAN, Internet: one line each | LAN: local, your own. WAN: connects distant places over a service provider's lines. Internet: a network of networks |
| K-L03-08 | What is the first question to ask about a network problem? | Where the destination is, and which parts of the path the message crosses |

---

<a id="l03_f"></a>
## Lesson sources

- R. Braden (ed.), *Requirements for Internet Hosts — Communication Layers*, RFC 1122, 1989: definition of a host, and how hosts differ from the devices that forward (*gateways*, now called routers).
- J. F. Kurose, K. W. Ross, *Computer Networking: A Top-Down Approach*, Pearson, 8th ed., 2021, ch. 1: the Internet as a network of networks, packet switching, clients and servers.
- Cisco, *What Is a Wireless LAN?*, <https://www.cisco.com/site/us/en/learn/topics/networking/what-is-a-wireless-lan.html>: the WLAN as a LAN over radio.
- Cisco, *Wireless LAN Design Guide for High Density Client Environments in Higher Education*, <https://www.cisco.com/c/dam/en_us/solutions/industries/docs/education/cisco_wlan_design_guide.pdf>, 2017: Wi-Fi as a shared medium.
- Cisco, official exam topics for 200-301 v2.0: no direct objective; vocabulary used in every domain.

Rossi's Garage, the library, and the dental practice are fictional.

---

[← Lesson 2 · Your lab](L02_il_tuo_laboratorio.md) · [Contents](../README.md#contents) · [Lesson 4 · Bits, bytes, and binary numbers →](L04_bit_byte_binario.md)
