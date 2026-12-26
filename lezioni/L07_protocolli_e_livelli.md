<a id="l07"></a>
# Lesson 7 · Shared rules: protocols and layers

*Part II · How messages travel*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural place for a break is after section 7.5. |
| **You need** | Your notebook; for the activity in 7.8, Packet Tracer and the file `L02_primo_lab.pkt` from L02. |
| **Before this lesson** | [L03 What a network is](L03_che_cos_e_una_rete.md): hosts, network devices, packets with a sender and a recipient. |
| **CCNA v2.0 exam** | No explicit objective, but the exam topics take this vocabulary for granted: “Layer 2”, “Layer 3”, “frame”, and “packet” appear everywhere. |

**By the end of this lesson, you will be able to:**

1. explain what a **protocol** is and why the rules have to be standard;
2. list the layers of the **TCP/IP** model and of the **OSI** model, and say what each one does;
3. explain **encapsulation**: how each layer adds its own “envelope”;
4. use the right names: **bit**, **frame**, **packet**, **segment**;
5. place a piece of information (an address, a cable, a website) at the right layer.

---

<a id="l07_1"></a>
## 7.1 Today's problem: the letter inside the envelope inside the package

Marta orders a spare part on the supplier's website. Between her PC and the supplier's server there are the provider's box, dozens of routers owned by different companies, copper cables, optical fibers, and maybe a radio link. The equipment comes from a hundred different brands, and nobody sat down to make each one work with each of the others.

And yet the order arrives, intact, in one second. How is that possible?

Think of an order sent by mail, the old-fashioned way. Marta writes the **letter** with the list of parts. She puts it in an **envelope** marked with the name of the purchasing department. The courier puts the envelope in a **package** with the address of the supplier's warehouse. The package travels in a **van** to the sorting center, then in another van, then in yet another. No driver reads the letter, and the letter knows nothing about the vans. Everyone does their own part of the job and trusts the others to do theirs.

Networks work in the same way. Today we will see how.

<a id="l07_p"></a>
### Take a guess

<a id="p-l07-01"></a>
**Take a guess · P-L07-01** · *prediction*

Marta emails a price quote to a customer, and it passes through one of the provider's routers. What does the router read?

- **A.** Only the address information it needs to choose the path.
- **B.** The whole quote, to check that it is correct.
- **C.** The whole quote, to translate it into the format of the next network.
- **D.** Nothing: it forwards the quote at random, and sooner or later it arrives.

<a id="p-l07-02"></a>
**Take a guess · P-L07-02** · *prediction*

The rules of networking are organized in **layers**, one on top of the other. What is the main advantage?

- **A.** Messages travel faster.
- **B.** Messages are encrypted this way, so nobody can read them.
- **C.** It is required by law.
- **D.** You can change one layer, for example by moving from cable to Wi-Fi, without changing all the others.

The answers will come in sections 7.3 and 7.7.

<a id="l07_r"></a>
### What you need to know already

<a id="r-l07-01"></a>
**Quick check · R-L07-01**

In L03 you saw the four ingredients of a network. Which one are we talking about today?

<details>
<summary>Feedback</summary>

The **rules**, that is, the **protocols**. The other three are devices, links, and messages. If you did not remember, reread [3.2 in L03](L03_che_cos_e_una_rete.md#l03_2).

</details>

<a id="r-l07-02"></a>
**Quick check · R-L07-02**

What is the difference between a host and a network device?

<details>
<summary>Feedback</summary>

A **host** uses the network: it is a sender or a recipient. A **network device** (switch, router) makes the network work: it forwards other devices' messages. Today you will discover that the two kinds of device “look at” different layers of the message. Reread [3.3 in L03](L03_che_cos_e_una_rete.md#l03_3).

</details>

---

<a id="l07_2"></a>
## 7.2 Protocols: written agreements

A **protocol** is a set of written rules about how two devices exchange a certain type of message: in what format, in what order, and what to do if something goes wrong. For example, the protocol that a browser uses to request a web page defines how to write the request, how to write the response, and what “page not found” means.

For this to work with equipment from a hundred brands, the rules must be **standard**: public, written by recognized organizations, and the same for everyone. You will come across two of these organizations more than any others.

| Organization | What it standardizes | What its documents are called |
| --- | --- | --- |
| **IETF** (*Internet Engineering Task Force*) | The protocols of the Internet: IP, TCP, UDP, DNS, HTTP… | **RFCs** (*Requests for Comments*), which are numbered: RFC 791 is IP |
| **IEEE** (*Institute of Electrical and Electronics Engineers*) | Local networks: Ethernet (802.3), Wi-Fi (802.11) | Numbered standards: IEEE 802.3 |

You have already seen a few RFCs in the sources at the end of the lessons: now you know what they are.

> **In the real world.** Alongside the standards there are **proprietary** protocols, invented by one company for its own products. Cisco has several, and some of them are in the exam topics, such as CDP (L33). They work well between Cisco devices, but with other brands you use the standard equivalent: for CDP, that is LLDP.

<a id="q-l07-01"></a>
**Stop and try · Q-L07-01** · *single choice*

Marta's PC is one brand, and the supplier's server is a completely different one. Why can they communicate?

- **A.** Because both follow the same public, standard protocols.
- **B.** Because the manufacturers make an agreement every time a new model comes out.
- **C.** Because the provider translates the messages from one brand to the other.
- **D.** Because only Cisco devices are used on the Internet.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct.
- **B.** That would be impossible: there are thousands of brands. The agreement is made only once, in the standard.
- **C.** The provider does not translate: it forwards messages that already follow the same rules.
- **D.** Cisco is widespread, but the Internet is made of devices from a great many brands, precisely because of the standards.

</details>

---

<a id="l07_3"></a>
## 7.3 The idea of layers

Sending a message from a PC to a server on the other side of the world is a huge problem. The trick is to **break it up** into smaller problems, each one given to a **layer**:

- one layer turns the bits into signals on the cable;
- one delivers the message to the next device, on the same network;
- one finds the path between different networks;
- one delivers it to the right **program** inside the computer, and recovers any lost pieces;
- and one, finally, deals with the actual content: the web page, the email, the order.

Each layer **offers a service** to the layer above and **uses the service** of the layer below. Most important of all, each one trusts the others without knowing how they work. The layer that finds the path between networks does not know whether there is a cable or Wi-Fi underneath.

So here is the answer to **P-L07-02**: it is **D**. If you move a laptop from cable to Wi-Fi, the browser, the shop software, and the way IP addresses are written do not change. Only the lowest part changes, the part that carries the bits to the next device. Layers do not make messages faster (**A**), and they do not encrypt them (**B**): encryption is a service that some layers *can* offer, not an effect of having layers. And no law requires them (**C**): they are a design choice, and one that has proved very successful.

---

<a id="l07_4"></a>
## 7.4 The TCP/IP model

The networks we use every day follow the **TCP/IP model**, named after its two most famous protocols. In this book we describe it with **five layers**, as the official exam guide from Cisco Press does; other Cisco materials use four (see the note below).

<a id="t-l07-01"></a>
**Table 7.1 · T-L07-01** · the five layers of the TCP/IP model

| No. | Layer | What it does | Example protocols | Typical device | In the mail analogy |
| --- | --- | --- | --- | --- | --- |
| 5 | **Application** | The content and the “conversation” between programs | HTTP (web), DNS (names), SMTP (email) | — (the hosts) | The letter with the order |
| 4 | **Transport** | Delivers to the right **program**; with TCP, also recovers lost pieces | TCP, UDP | — (the hosts) | The envelope marked “Attention: purchasing department” |
| 3 | **Network** | **IP** addresses and the path **between networks** | IP (IPv4, IPv6) | **Router** | The package with the warehouse address |
| 2 | **Data link** | Delivers to a neighbor **on the same local network**; **MAC** addresses | Ethernet, Wi-Fi | **Switch**, access point | The van's label, good for one stage of the trip |
| 1 | **Physical** | The bits as signals: voltages, light, radio waves | The “physical” parts of Ethernet and Wi-Fi | Cables, connectors, fibers | The road the van drives on |

Read it from bottom to top: the lower layers are close to the cable, the upper ones close to the user. Notice two things:

- there are two **addresses**, at two different layers: the **MAC** address (L05) at Layer 2, for delivery on the local network, and the **IP** address (L02, L04) at Layer 3, for the path between networks. You will fully understand why we need both in L20;
- the devices you know from L03 each have a “home” layer: a **switch** works at **Layer 2**, a **router** at **Layer 3**. This is why technicians say “a Layer 2 device” or “a Layer 3 device”.

> **Under the hood · Four or five?** The original document (RFC 1122) describes the TCP/IP model with **four** layers: the physical and data link layers are combined into a single layer (the *link* layer) that gives access to the network. Many books keep them separate, as we do, because it helps you think clearly: a broken cable and a wrong MAC address are very different problems. If you also study with the Cisco NetAcad courses, you will find the four-layer version, with these names: *Application*, *Transport*, *Internet* (our “network” layer), and *Network Access* (data link plus physical).

---

<a id="l07_5"></a>
## 7.5 The OSI model

There is a second model, created a few years after the first work on TCP/IP. Networks built on it never came into common use. It is the **OSI model** (*Open Systems Interconnection*), with **seven** layers. So why study it? Because its **vocabulary** won: when a technician says “it's a Layer 1 problem” or “a Layer 3 switch”, they are using the OSI numbers.

<a id="f-l07-01"></a>
**Figure 7.1**

![The OSI model with seven layers next to the TCP/IP model with five. Physical, data link, network, and transport match one to one; the session, presentation, and application layers of OSI form the single application layer of TCP/IP.](../figure/L07/F-L07-01.svg)

The seven OSI layers next to the five of the TCP/IP model: OSI layers 5, 6, and 7 correspond to the single application layer of TCP/IP.

| OSI | Name | What it does | In TCP/IP |
| --- | --- | --- | --- |
| 7 | Application | Services for programs | Application |
| 6 | Presentation | Data format, encoding, encryption | Application |
| 5 | Session | Opening and closing “conversations” | Application |
| 4 | Transport | As in TCP/IP | Transport |
| 3 | Network | As in TCP/IP | Network |
| 2 | Data link | As in TCP/IP | Data link |
| 1 | Physical | As in TCP/IP | Physical |

To remember the order from the bottom up: “**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way” (Physical, Data link, Network, Transport, Session, Presentation, Application).

> **Common mistake · Mixing up the numbers.** “Layer 4” means **transport** in both models, but “Layer 5” is the session layer in OSI, while in our TCP/IP model it is the application layer. A practical rule: when you hear a **number**, think OSI. That is how technicians talk, and it is how exam questions are written.

<a id="q-l07-02"></a>
**Stop and try · Q-L07-02** · *single choice*

A colleague says: “It's a Layer 3 problem.” What are they probably talking about?

- **A.** A damaged cable.
- **B.** A MAC address.
- **C.** A program that won't open.
- **D.** IP addresses or the path between networks.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The cable is Layer **1**.
- **B.** The MAC address is at Layer **2**.
- **C.** The program is at the application layer, Layer 7 of OSI.
- **D.** Correct: Layer 3 is the network layer, with IP addresses and routers.

</details>

> **Break.** If you need one, stop here. When you come back, try to write the seven OSI layers from memory, from the bottom up, with an example for each of the first four.

---

<a id="l07_6"></a>
## 7.6 Encapsulation: envelopes inside envelopes

Now let's set the layers in motion. When Marta sends the order, the message goes **down** the layers of her PC, from top to bottom. Each layer takes what it receives from above, **without opening it**, and adds its own **header** in front: the information that this layer needs. It is like putting the letter in an envelope and the envelope in a package, and writing on each wrapper only what is useful to the person who will handle it. This process is called **encapsulation**.

When it arrives at the server, the message goes back **up** the layers: each one reads its own header, removes it, and passes the rest to the layer above. This is called **decapsulation**.

The message, with the envelopes it has so far, has a different name at each layer. The general name is **PDU** (*Protocol Data Unit*).

<a id="t-l07-02"></a>
**Table 7.2 · T-L07-02** · the names of the PDUs

| Layer | What it adds | Name of the PDU |
| --- | --- | --- |
| Application | — (it is the content) | **data** |
| Transport | TCP or UDP header (with the **ports**, which indicate the program) | **segment** (with UDP, also called a *datagram*) |
| Network | IP header (with the **IP** addresses) | **packet** |
| Data link | Ethernet header (with the **MAC** addresses) **and** a trailer at the end, used for checking | **frame** |
| Physical | — turns everything into signals | **bits** |

Normally the data link layer is the only one that also adds something **at the end**: a small check field that makes it possible to discover whether the frame was damaged on the way. You will see it in L11. Until now we have used “packet” in a general sense, as in L03. From here on, when precision matters, we will use the right name.

<a id="es-l07-01"></a>
**Worked example · ES-L07-01** · Marta's order, layer by layer

1. **Application.** The browser writes the request: “send the order: 2 oil filters, 1 belt”. This is the **data**.
2. **Transport.** TCP adds its header, which includes the **port** number of the web service on the server and a sequence number for putting the pieces back together. Now it is a **segment**.
3. **Network.** IP adds the IP address of Marta's PC (the sender) and that of the supplier's server (the recipient). Now it is a **packet**.
4. **Data link.** Ethernet adds the MAC address of Marta's network card and the MAC address of the **next device** on the path (the provider's box: the server is far away), plus the trailer. Now it is a **frame**.
5. **Physical.** The network card turns the frame into **bits**, that is, into electrical signals on the cable.

**What to notice:** the destination MAC address in step 4 is **not** the server's. It belongs to the first device on the path. Layer 2 handles one stage of the trip at a time; Layer 3 organizes the whole trip.

<a id="f-l07-02"></a>
**Figure 7.2**

![The order data goes down the layers of the PC: the transport layer adds the TCP header to form a segment, the network layer adds the IP header to form a packet, the data link layer adds the Ethernet header and the trailer to form a frame, and the physical layer transmits it as bits. On the server the process is reversed.](../figure/L07/F-L07-02.svg)

On the way down, each layer adds its own header; on the way up, each layer removes its own.

<a id="q-l07-03"></a>
**Stop and try · Q-L07-03** · *single choice*

What is the PDU of the data link layer called, the one that contains the MAC addresses?

- **A.** Segment
- **B.** Packet
- **C.** Frame
- **D.** Bits

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The segment is at the transport layer.
- **B.** The packet is at the network layer, with the IP addresses.
- **C.** Correct: the frame, with the MAC addresses in the header at the front and the trailer at the end.
- **D.** Bits are what travels at the physical layer.

To remember them from the top down: **data, segment, packet, frame, bits**. Some people use “**D**on't **S**ome **P**eople **F**ear **B**irthdays?” or make up a sentence of their own: the best one is the one you remember.

</details>

---

<a id="l07_7"></a>
## 7.7 Who looks at what

Now we can answer **P-L07-01**: it is **A**. Each device opens only the envelopes it needs.

- A **switch** reads the header of the **frame** (Layer 2): the destination MAC address is all it needs to decide which port to send the frame out of. It does not open the packet.
- A **router** opens the frame, reads the header of the **packet** (Layer 3), chooses the path based on the destination IP address, and then **puts the packet in a new frame**, suitable for the next stage of the trip. To choose the path, it needs neither the segment nor the data. (Later you will see two features, NAT in L45 and extended ACLs in L56, that let a router look at the ports too.)
- Only the destination **host** goes up through all the layers to the content.

The router does not check the quote (**B**): that is not its job. It does not “translate” it (**C**): it changes only the outer envelope, the frame, for the next stage, while the IP packet travels essentially intact from one end to the other (with a few exceptions, such as NAT in L45, which changes an address). And it does not forward at random (**D**): it chooses the path based on the address, as you will see in Part V.

<a id="f-l07-03"></a>
**Figure 7.3**

![A frame passes through a switch, which reads only the Layer 2 header, and a router, which removes the frame, reads the IP address of the packet, and puts it in a new frame for the next stage of the trip.](../figure/L07/F-L07-03.svg)

Along the path, the switch looks only at the frame; the router opens the frame, reads the packet, and puts it in a new frame.

<a id="cg-l07-01"></a>
**Guided case · CG-L07-01** · which layer is it at?

Fill in the number of the OSI layer.

| Information | Layer |
| --- | --- |
| The PC's network cable is unplugged | 1 |
| The IP address `192.168.10.20` | **____** |
| The printer's MAC address `A4:5E:60:0B:3C:9F` | **____** |
| The port of the web service on the server | **____** |
| The text of the supplier's page | **____** |
| The Wi-Fi signal is very weak | **____** |

<details>
<summary>Feedback</summary>

| Information | Layer |
| --- | --- |
| The PC's network cable is unplugged | 1 |
| The IP address `192.168.10.20` | **3** |
| The printer's MAC address | **2** |
| The port of the web service | **4** |
| The text of the page | **7** |
| The Wi-Fi signal is very weak | **1** |

The last one is a little tricky: Wi-Fi is a standard for Layers 1 and 2, but the **strength of the signal** is a physical matter, so it is Layer 1. If you wrote 2, you were thinking about “Wi-Fi” and not about “signal”. That is reasonable, but always look at what the problem is really about.

</details>

<a id="ct-l07-01"></a>
**Your turn · CT-L07-01** · from the bottom up

The garage's printer, connected over Wi-Fi, sometimes does not print. An experienced technician thinks **layer by layer, from the bottom up**: first they check Layer 1, then Layer 2, then Layer 3, and so on. For each of the first three layers, write one question the technician might ask and one check they could do with what you know so far.

<details>
<summary>Solution</summary>

One possible answer:

- **Layer 1 (physical):** “Does the printer get a good Wi-Fi signal?” Check: look at the signal indicator on the printer's panel; move the printer closer to the provider's box and see whether the problem goes away.
- **Layer 2 (data link):** “Is the printer really connected to the right Wi-Fi network?” Check: in the printer's menu, look at the name of the network and at the status, which should be “connected”.
- **Layer 3 (network):** “Does the printer have an IP address, and can the PC reach it?” Check: read the IP address on the printer's panel and `ping` that address from Marta's PC (L02).

Any question about the right layer is fine. There is a logic to working “from the bottom up”: if Layer 1 does not work, there is no point in checking addresses. You will see the complete method in L65.

</details>

---

<a id="l07_8"></a>
## 7.8 See the layers in Packet Tracer

<a id="a-l07-01"></a>
**Activity · A-L07-01** · opening the envelopes

1. In Packet Tracer, open the file `L02_primo_lab.pkt` (if you did not save it, rebuild the L02 network in a few minutes: two or three PCs and a switch).
2. Switch to **Simulation** mode and, with *Edit Filters*, leave only **ICMP** visible.
3. Run `ping 192.168.1.11` from the Command Prompt on PC0, **without** moving the simulation forward: the envelope stays on PC0.
4. Click the envelope waiting on PC0 (if it has already left, or if you see only an ARP envelope, click the first ICMP line in the event list). A window opens with the **OSI Model** tab: look at the column of outbound layers (*Out Layers*), where the ones in use are highlighted.
5. Move the envelope forward to the switch and click it again. Write in your notebook: **up to which layer does the switch go?**

<details>
<summary>What to expect</summary>

On PC0 you should see Layers 3, 2, and 1 active: ping uses a protocol that sits at the network layer (ICMP, L21), so the upper layers are not involved. On the switch you should see only Layers **2 and 1**: it reads the frame and forwards it without opening the packet. Just as we said in 7.7. If Layer 1 is not active on PC0, the PC is probably still looking for PC1's MAC address with ARP (L20), and the ping has to wait. Let the ping finish, run it again, and look at the new envelope.

The names of the tabs may change slightly between versions of Packet Tracer; look for the one that shows the numbered layers.

</details>

---

<a id="l07_9"></a>
## 7.9 Explain it in your own words

<a id="e-l07-01"></a>
**Explain it in your own words · E-L07-01** · *open answer*

Explain to Marta, in 5–7 lines and using the mail analogy, why her order reaches the supplier even though it passes through devices of so many different brands. Use the words protocol, layer, encapsulation, and router.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that everyone follows the same standard **protocols**;
- explains that each **layer** does a different job and trusts the others;
- describes **encapsulation** as envelopes inside envelopes;
- says that a **router** looks only at the address it needs, not at the content.

**Example:** “It's like sending a package: you write the order and put it in an envelope, and the courier puts the envelope in a package with the address on it. In a network, each layer adds its own envelope: this is encapsulation. Along the way, routers of a thousand different brands read only the address on the package and pass it on, without opening your letter. It works because they all follow the same protocols, which are written, public rules.”

</details>

---

<a id="l07_r2"></a>
## Summary

- A **protocol** is a set of written rules for exchanging messages. **Standards** (the IETF's RFCs, IEEE 802) let different brands understand each other.
- The rules are organized in **layers**: each one offers a service to the layer above and uses the service of the layer below. You can change one layer without touching the others.
- **TCP/IP** (5 layers in this book): physical, data link, network, transport, application.
- **OSI** (7 layers): physical, data link, network, transport, session, presentation, application. When you hear a layer **number**, think OSI.
- Two addresses: **MAC** at Layer 2 (one stage), **IP** at Layer 3 (the whole trip).
- **Encapsulation:** on the way down, each layer adds a header; **decapsulation:** on the way up, each one removes its own.
- PDUs from the top down: **data, segment, packet, frame, bits**. The frame also has a trailer for checking.
- A **switch** looks at the frame (Layer 2); a **router** looks at the packet (Layer 3) and puts it in a new frame; only the destination host gets to the content.

---

<a id="l07_v"></a>
## 7.10 Lesson quiz

Ten questions; the last three review L04, L05, and L06. Write down how sure you are, then check your answers in section 7.11.

<a id="v-l07-01"></a>
### V-L07-01 · put in order

Put these in order from Layer 1 to Layer 7 of the OSI model.

- **A.** Transport
- **B.** Physical
- **C.** Application
- **D.** Network
- **E.** Session
- **F.** Data link

*(Presentation, Layer 6, is already in its place between Session and Application.)*

<a id="v-l07-02"></a>
### V-L07-02 · matching

Match each PDU with its layer.

| PDU | Layer |
| --- | --- |
| 1. Frame | a. Network |
| 2. Packet | b. Transport |
| 3. Segment | c. Physical |
| 4. Bits | d. Data link |

<a id="v-l07-03"></a>
### V-L07-03 · single choice

Which organization publishes the RFCs, such as the one that describes IP?

- **A.** The IEEE
- **B.** The IETF
- **C.** Cisco
- **D.** The provider in each country

<a id="v-l07-04"></a>
### V-L07-04 · true or false, with reasons

“To forward a packet, a router has to read its application content, for example the text of an email.”

<a id="v-l07-05"></a>
### V-L07-05 · find the mistake

A student writes: “In encapsulation, the network layer adds the MAC addresses and the data link layer adds the IP addresses.” Correct it.

<a id="v-l07-06"></a>
### V-L07-06 · scenario

A user says: “Since this morning no websites open, and the light next to the network cable is off.” Which OSI layer do you start from, and why?

<a id="v-l07-07"></a>
### V-L07-07 · open answer

In example ES-L07-01, why is the destination MAC address of the frame that leaves Marta's PC not the address of the supplier's server?

<a id="v-l07-08"></a>
### V-L07-08 · review L06 · calculation

A link runs at 1 Gbit/s. How many seconds does it take, ideally, to transfer a 250 MB file?

<a id="v-l07-09"></a>
### V-L07-09 · review L05 · single choice

How many bits does a MAC address contain?

- **A.** 12
- **B.** 32
- **C.** 48
- **D.** 128

<a id="v-l07-10"></a>
### V-L07-10 · review L04 · calculation

Write the number **20** in 8-bit binary.

---

<a id="l07_s"></a>
## 7.11 Explained solutions

<a id="s-v-l07-01"></a>
### Solution V-L07-01

**Correct order: B, F, D, A, E, C** (Physical, Data link, Network, Transport, Session, [Presentation], Application). With the sentence: “Please Do Not Throw Sausage Pizza Away”.

<a id="s-v-l07-02"></a>
### Solution V-L07-02

**1–d, 2–a, 3–b, 4–c.**

<a id="s-v-l07-03"></a>
### Solution V-L07-03

**Correct answer: B.**

- **A.** The IEEE writes the standards for local networks (802.3, 802.11), not the RFCs.
- **B.** Correct.
- **C.** Cisco writes the documentation for its own products and some proprietary protocols; many of its engineers take part in the IETF, but the RFCs belong to the IETF.
- **D.** Providers apply the standards; they do not write them.

<a id="s-v-l07-04"></a>
### Solution V-L07-04

**False.** The router reads the header of the **packet** (Layer 3), in particular the destination IP address, and does not open the inner envelopes. Only the destination host reads the application content. (Some features and devices can look deeper, such as NAT in L45, extended ACLs in L56, and certain firewalls; but a router does not need this to forward packets.)

<a id="s-v-l07-05"></a>
### Solution V-L07-05

The student swapped the two layers: the **network** layer adds the **IP** addresses, and the **data link** layer adds the **MAC** addresses (plus the trailer).

<a id="s-v-l07-06"></a>
### Solution V-L07-06

From **Layer 1**, the physical layer. The fact that the light is off suggests that there is no physical link: an unplugged or broken cable, or a port that is off. Until Layer 1 works, there is no point in checking addresses or websites. This is the “from the bottom up” method of CT-L07-01.

<a id="s-v-l07-07"></a>
### Solution V-L07-07

Because Layer 2 handles **only one stage of the trip**, the one to the next device. The server is on another network, far away: the frame has to reach the first device on the path, the provider's box, which acts as a router. The **IP** address, at Layer 3, is what guides the packet all the way to the server. At each router the packet is put in a new frame, with new MAC addresses.

<a id="s-v-l07-08"></a>
### Solution V-L07-08

**2 seconds.** 250 MB × 8 = 2,000 Mbit; 1 Gbit/s = 1,000 Mbit/s; 2,000 ÷ 1,000 = 2 s. If you got stuck, reread [6.6 in L06](L06_velocita_e_misure.md#l06_6).

<a id="s-v-l07-09"></a>
### Solution V-L07-09

**Correct answer: C.**

- **A.** 12 is the number of **hexadecimal digits**.
- **B.** 32 is the number of bits in an IPv4 address.
- **C.** Correct: 48 bits, 6 bytes.
- **D.** 128 is the number of bits in an IPv6 address.

Reread [5.7 in L05](L05_esadecimale.md#l05_7).

<a id="s-v-l07-10"></a>
### Solution V-L07-10

**`00010100`** = 16 + 4. Reread the [subtraction method in L04](L04_bit_byte_binario.md#l04_4).

---

<a id="l07_k"></a>
## 7.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L07-01 | What is a protocol? | A set of written rules for exchanging a type of message |
| K-L07-02 | Who writes the RFCs? And the 802 standards? | The IETF; the IEEE |
| K-L07-03 | The five TCP/IP layers in this book, from the bottom up? | Physical, data link, network, transport, application |
| K-L07-04 | The seven OSI layers, from the bottom up? | Physical, data link, network, transport, session, presentation, application |
| K-L07-05 | What is encapsulation? | On the way down the layers, each one adds its own header |
| K-L07-06 | The PDUs, from the top down? | Data, segment, packet, frame, bits |
| K-L07-07 | At which layer does a switch work? And a router? | Switch: 2 (MAC, frame). Router: 3 (IP, packet) |
| K-L07-08 | What does a router do with a frame it receives? | It opens the frame, reads the packet, and puts it in a new frame for the next stage |

---

<a id="l07_f"></a>
## Lesson sources

- R. Braden (ed.), *Requirements for Internet Hosts — Communication Layers*, RFC 1122, 1989: the four-layer TCP/IP model.
- ISO/IEC 7498-1:1994, *Open Systems Interconnection — Basic Reference Model*: the seven OSI layers.
- J. Postel (ed.), *Internet Protocol*, RFC 791, 1981.
- W. Odom, *CCNA 200-301 Official Cert Guide, Volume 1*, Cisco Press, 2nd ed., 2024: the five-layer TCP/IP model and the names of the PDUs. The 2nd edition follows exam v1.1; the 3rd is announced for the end of December 2026.
- Cisco Press, *Network Communication Models*, <https://www.ciscopress.com/articles/article.asp?p=3192417&seqNum=6>: the four-layer TCP/IP model, with the names of the layers (accessed December 22, 2026).
- Cisco, official exam topics for 200-301 v2.0.

The names of the tabs in Packet Tracer may vary between versions.

---

[← Lesson 6 · Speed and units](L06_velocita_e_misure.md) · [Contents](../README.md#contents) · [Lesson 8 · Devices and topologies →](L08_dispositivi_e_topologie.md)
