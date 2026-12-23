<a id="l72"></a>
# Lesson 72 · SD-WAN and modern sites

*Part XI · Beyond the exam*

| | |
| --- | --- |
| **Time** | About an hour and three quarters. The natural place for a break is after section 72.5. |
| **You need** | A notebook and a pencil. Packet Tracer stays closed today: it does not simulate SD-WAN, and section 72.9 tells you what to use instead. |
| **Before this lesson** | [L59 VPNs and IPsec](L59_vpn_ipsec.md#l59) and [L61 Ways of managing a network](L61_gestione_rete.md#l61). [L66](L66_progetto_finale.md#l66), [L70](L70_bgp.md#l70), and [L71](L71_qos.md#l71) are useful too. |
| **CCNA v2.0 exam** | **Beyond the exam.** The basic ideas, though, are the ones from L61: separate planes, controllers, overlays. |

**By the end of this lesson, you will be able to:**

1. name the **limits** of a network between sites that is built one tunnel at a time;
2. tell the **underlay** from the **overlay**;
3. explain the four planes of SD-WAN (management, control, data, **orchestration**) and which component handles each one in Cisco Catalyst SD-WAN;
4. describe what happens when the router of a new site is switched on;
5. read an **application policy** and predict which line it will choose;
6. compare SD-WAN with the VPNs you have already built, and say **when it is not worth it**.

---

<a id="l72_1"></a>
## 72.1 Today's problem: five sites

Rossi Tires is doing well. So well that Marta has two sheets of paper on her desk: two premises, in two different towns, for two more **stores**. Nothing is decided yet, but she wants to work out the costs first.

> “For the third site we wrote the project, the tunnel, and the ACLs, and we changed the router here. Do we do it all over again for the fourth and the fifth? And what if one day the stores need to talk to each other?”

Then she pulls out a supplier's flyer: “SD-WAN: all your sites in one click”.

> “Is this the future, or is it advertising?”

A bit of both. By the end of this lesson you will be able to answer her.

<a id="l72_p"></a>
### Take a guess

<a id="p-l72-01"></a>
**Take a guess · P-L72-01** · *prediction*

A company moves to SD-WAN. What carries the packets from one site to another?

- **A.** A new private network, laid by the SD-WAN supplier.
- **B.** The same lines as before, such as the Internet lines, with tunnels on top.
- **C.** The central controller: every packet goes through it.
- **D.** The supplier's cloud, which replaces the providers.

<a id="p-l72-02"></a>
**Take a guess · P-L72-02** · *prediction*

At 10 in the morning, the SD-WAN controller becomes unreachable for an hour. The sites' Internet connections are working. What happens to the shop software that a store uses through the tunnel?

- **A.** It stops immediately.
- **B.** It works, but without encryption.
- **C.** It keeps working as before.
- **D.** It works only at the site where the controller is.

The answers come in sections 72.3 and 72.4.

<a id="l72_r"></a>
### What you need to know already

<a id="r-l72-01"></a>
**Quick check · R-L72-01**

In an IPsec tunnel between two sites, which addresses does the provider see? And which ones do the PCs see?

<details>
<summary>Feedback</summary>

The provider sees only the **public** addresses of the two routers, in the outer header. The PCs use their own **private** addresses, which travel encrypted inside. Reread [59.4 in L59](L59_vpn_ipsec.md#l59_4).

</details>

<a id="r-l72-02"></a>
**Quick check · R-L72-02**

What are the three planes of a network device, and what does each one do?

<details>
<summary>Feedback</summary>

**Data** plane: forwards the packets. **Control** plane: decides the paths (OSPF, for example). **Management** plane: the way in for configuring and observing the device (SSH, SNMP). Reread [61.3 in L61](L61_gestione_rete.md#l61_3).

</details>

<a id="r-l72-03"></a>
**Quick check · R-L72-03**

What does *zero-touch provisioning* mean?

<details>
<summary>Feedback</summary>

A new device, once connected to power and to the Internet, contacts its management system **by itself** and downloads the configuration prepared for it. Reread [61.5 in L61](L61_gestione_rete.md#l61_5).

</details>

---

<a id="l72_2"></a>
## 72.2 The limits of the traditional WAN

A network between distant sites is called a **WAN**, as you know from L03. You built Marta's, and it is well made: a point-to-point link to the body shop, its backup VPN, a tunnel to Rossi Tires, and OSPF advertising the networks. With three sites, it works and it is manageable.

The problems grow with the number of sites.

**1. Every site is configured by hand.** A tunnel has two ends, so a new site means touching **at least two** routers, one of them in production. With Ansible (L62) you write the configuration faster, but the logic is the same: one file per device.

**2. The tunnels multiply.** If every site has to talk **directly** to all the others (a *full mesh*), the number of connections between *n* sites is:

> n × (n − 1) ÷ 2

<a id="es-l72-01"></a>
**Worked example · ES-L72-01** · how many tunnels for how many sites

Five sites, full mesh. How many tunnels, and how many tunnel ends to configure?

1. Each site talks to the other four: 5 × 4 = 20.
2. This way, though, every tunnel is counted twice, once per end: 20 ÷ 2 = **10 tunnels**, **20 ends**.

<a id="t-l72-01"></a>
**Table 72.1 · T-L72-01** · a full mesh grows fast

| Sites | Tunnels | Ends to configure |
| --- | --- | --- |
| 3 | 3 | 6 |
| 5 | 10 | 20 |
| 10 | 45 | 90 |
| 20 | 190 | 380 |

And if every site has **two** lines, and you want to use both, the number of tunnels at least doubles.

**The reasoning in brief:** when the number of sites doubles, the number of tunnels **more than quadruples**. This is why people usually settle for a **star** design (*hub-and-spoke*, like the hub and spokes of a wheel): all the tunnels go to the central site. Five sites, four tunnels.

**3. The star makes the path longer.** If store 4 calls store 5, the traffic goes to the garage and back out again: twice over the same line. It is even worse when **all** Internet access goes through the central site, so that a single firewall can check it: a store that opens a cloud application goes all the way to the garage and back. This is called *backhaul*.

**4. The router does not know what it is carrying.** OSPF chooses the path by **cost** (L39), which is the same for all traffic. If line A loses 3% of its packets but is up, OSPF is perfectly happy with it: the phone calls get choppy, but the traffic stays on that line.

**5. The backup sits idle.** A line you pay for all year and use for two days: this is the *floating* route of L37 and L70.

<a id="q-l72-01"></a>
**Stop and try · Q-L72-01** · *calculation*

A chain has 8 sites. How many tunnels does a full mesh need? And a star? How many new tunnels does the ninth site need in each case?

<details>
<summary>Feedback</summary>

Full mesh: 8 × 7 ÷ 2 = **28**. Star: **7**, one for each site that is not the hub. The ninth site: **8** new tunnels in the mesh (one to each of the others), **1** in the star.

</details>

---

<a id="l72_3"></a>
## 72.3 Two networks, one on top of the other

The idea of **SD-WAN** (*Software-Defined WAN*) starts from a distinction that you have actually been using since L59.

- The **underlay** (the network “underneath”) is the real transport: the providers' lines, the fiber, 4G or 5G. Its only job is to get a packet from one public address to another.
- The **overlay** (the network “on top”) is the **logical** network between your sites, made of tunnels. This is where your private addresses, your rules, and your routes live.

Think of a delivery company. The highways are maintained by someone else, and everybody uses them: they are the underlay. The **delivery rounds** of your vans are planned by you: they are the overlay. If a highway is closed, you change the round; the map of your deliveries stays the same.

Here is the answer to **P-L72-01**: it is **B**. SD-WAN does not lay cables (**A**) and does not replace the providers (**D**): it uses the lines that are already there, even if they are of different kinds, and builds tunnels on top of them. And the packets go from site to site without passing through the controller (**C**), as you will see in a moment. In practice, this means that if all of a store's lines are down, **no** SD-WAN can connect it.

<a id="f-l72-01"></a>
**Figure 72.1**

![Two layers, one above the other. At the bottom, the providers' networks, with many routers and interwoven paths. At the top, five sites: two tunnels exist today, from the garage to the body shop and from the garage to Rossi Tires; the others, dashed, would be possible with SD-WAN. Vertical lines connect each site to its physical line.](../figure/L72/F-L72-01.svg)

Below, the providers' lines; above, the logical network between the sites: the same five points, two different maps. The dashed tunnels do not exist today.

Nothing new so far: `Tunnel2` to Rossi Tires is an overlay too. In the figure, today's tunnels are the two solid ones; the dashed ones complete the mesh, and SD-WAN could create them by itself. What is new is **who** builds and manages the tunnels.

<a id="q-l72-02"></a>
**Stop and try · Q-L72-02** · *classification*

Underlay or overlay?

1. The garage's fiber line, address `198.51.100.37`.
2. The route for `192.168.30.0/24` that goes through the tunnel.
3. A provider's router somewhere along the way.
4. The rule “phone calls between the sites prefer line A”.

<details>
<summary>Feedback</summary>

1 **underlay**; 2 **overlay** (private network, logical path); 3 **underlay**; 4 **overlay**: it is your own policy, and the providers know nothing about it.

</details>

---

<a id="l72_4"></a>
## 72.4 Four planes, four jobs

In L61 you saw that a controller can take over some of the devices' decisions and leave them the work of forwarding. SD-WAN brings this idea to distant sites, and adds a fourth plane to the three you know: **orchestration**, that is, helping the components find and recognize each other.

Every product does this in its own way. Here we follow Cisco's, **Cisco Catalyst SD-WAN**.

<a id="t-l72-02"></a>
**Table 72.2 · T-L72-02** · the components of Cisco Catalyst SD-WAN

| Plane | Component | Previous name | What it does |
| --- | --- | --- | --- |
| **Orchestration** | **SD-WAN Validator** | vBond | welcomes new arrivals, verifies their identity, tells them where to find the others, helps devices that are behind NAT |
| **Management** | **SD-WAN Manager** | vManage | the dashboard: configurations, policies, software, statistics, APIs |
| **Control** | **SD-WAN Controller** | vSmart | distributes routes, keys, and policies to everyone |
| **Data** | **edge router** (*WAN Edge*) | vEdge / cEdge | sits at the site: builds the tunnels and forwards the traffic |

The new names appeared in 2023, with releases 20.12 and IOS XE 17.12. You will still find the old ones everywhere, even in command outputs: learn **both** columns.

The first three are software, usually hosted in the cloud by the vendor or by a provider. What you receive is an address and a dashboard. Only the fourth one is at the sites: a router that looks a lot like the ones you know. Many models with IOS XE can work in either mode, autonomous or SD-WAN; for each model, you check the compatibility table.

Here is a picture to help you remember them, the airport:

- the **Validator** is the ID check: are you really who you say you are? Your gate is over there;
- the **Manager** is the airport management: it decides the schedules and the rules;
- the **Controller** is the control tower: it tells every plane which routes to use;
- the **Edges** are the planes. The passengers are **only** here.

The analogy has a limit: without the tower, planes do not take off. In SD-WAN, however, the planes already in the air keep flying. Here is the answer to **P-L72-02**: it is **C**. The users' packets go **from edge to edge**, encrypted, and never touch the three central components. If the Controller does not answer, the routers carry on with the last routes and keys they received, for a set period (in Cisco products the default is 12 hours). So nothing stops immediately (**A**), the encryption stays (**B**), and no site has special treatment (**D**). What you lose is the ability to **make changes**: no new sites, no new policies.

<a id="f-l72-02"></a>
**Figure 72.2**

![At the top, the three central components of SD-WAN: Validator, Manager, and Controller. At the bottom, the routers of three sites, joined by encrypted tunnels. From above, the routers receive identity, configuration, routes, and keys. User data travels only in the tunnels between the routers, even when the central components do not answer.](../figure/L72/F-L72-02.svg)

At the top, those who decide; at the bottom, those who carry. The thin lines are for control; the thick tubes carry the data.

<a id="q-l72-03"></a>
**Stop and try · Q-L72-03** · *single choice*

The technician wants to change the NTP servers of all the edge routers in one go. Which component should the technician use?

- **A.** Manager
- **B.** Validator
- **C.** Controller
- **D.** Each router, over SSH

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: configuration belongs to the management plane. You change the template once, and the Manager applies it to all the routers.
- **B.** The Validator takes care of admission and identity, not configurations.
- **C.** The Controller distributes routes, keys, and policies; the router's settings are not its business.
- **D.** This is exactly the way of working that SD-WAN wants to avoid. And a change made by hand, on a router managed by the Manager, is either not allowed or overwritten.

</details>

---

<a id="l72_5"></a>
## 72.5 The morning Store 4 opens

Let's watch the pieces work together. The new store's router is still in its box. The technician has already registered its serial number and assigned it a configuration **template**: the same one as Rossi Tires, with different values for the name and the networks.

1. Someone connects the router to power and to the Internet line. The router gets an address and looks for the **Validator** (with automatic onboarding, a Cisco service tells it which Validator belongs to its company).
2. The router and the Validator **authenticate** each other, using **certificates** (L59). If the serial number is not on the list, it all ends here. Otherwise, the Validator gives the router the addresses of the Manager and the Controller.
3. The router connects to the **Manager** and receives its configuration.
4. It connects to the **Controller** and, with a protocol called **OMP** (*Overlay Management Protocol*), advertises its own networks. The Controller passes them on to the other routers, and tells the new router about theirs.
5. The router opens the **IPsec tunnels** to the other sites and starts measuring them.

Nobody touched the garage's router. This is the difference from L59 and L66.

### Three words you will come across

**OMP** is similar to a routing protocol, but the edge routers are **not neighbors of each other**: each one talks only to the Controller. With 20 sites, OSPF in a full mesh would need 190 adjacencies; here 20 conversations are enough (one per site, for each Controller).

A **TLOC** (*Transport Locator*) is the point where a site attaches to **one** line. It is made of three things: the address that identifies the router (**system IP**), the **color** of the line, and the type of encapsulation (usually IPsec). The garage, with two lines, has two TLOCs. An OMP route says: “the network `192.168.30.0/24` is behind **this** TLOC”.

**Color** is just a label for the type of line, chosen from a list: `biz-internet`, `public-internet`, `lte`, `mpls`, and others. It lets you write rules such as “voice on `biz-internet`” without naming providers or addresses.

> **Under the hood · What about IKE?** In L59, each pair of routers negotiated its keys with IKE. Here, each router generates its **own** key and hands it to the Controller, which uses OMP to distribute it to the others, inside connections that are already encrypted. There is no pair-by-pair negotiation: this is what makes hundreds of tunnels manageable. The data itself then travels in IPsec with ESP, as you already know.

**BFD** (*Bidirectional Forwarding Detection*) is the health check. Inside **every** tunnel, the two routers exchange small packets, normally **one per second**. They have two uses: noticing that the tunnel is dead (seven missed in a row, about **7 seconds**), and **measuring** loss, latency, and jitter. These three measurements, the same as in [71.2](L71_qos.md#l71_2), are the fuel for the next section.

<a id="q-l72-04"></a>
**Stop and try · Q-L72-04** · *put in order*

Put the steps for bringing an edge router into service in order.

- **A.** It receives its configuration from the Manager.
- **B.** It opens the IPsec tunnels to the other sites.
- **C.** It authenticates with the Validator.
- **D.** It exchanges routes with the Controller, using OMP.

<details>
<summary>Feedback</summary>

**Correct order: C, A, D, B.**

Identity, configuration, routes and keys, tunnels. The tunnels come last: without the information from the Controller, the router would not know which routers to open them to.

</details>

> **Break.** If you need one, stop here. When you come back, answer without looking: what is the difference between underlay and overlay? What are the four components, with their old names? Which of the four sees the users' data?

---

<a id="l72_6"></a>
## 72.6 Choosing the path by application

This is the advantage you can really feel. If a site has two lines, and every tunnel is measured all the time, you can write a rule like this:

> “Phone calls between the sites use line A, **as long as** loss, latency, and jitter stay within the target. Otherwise, they use another line that meets it.”

This is called **application-aware routing**. It has three ingredients:

1. the **application**: recognized by addresses, ports, DSCP, or content, as in [71.4](L71_qos.md#l71_4);
2. the **SLA class**: the maximum limits for loss, latency, and jitter. SLA stands for *Service Level Agreement*;
3. the **preference**: which color to use if more than one is good enough.

<a id="cg-l72-01"></a>
**Guided case · CG-L72-01** · which line, for which traffic?

It is 10 o'clock. Between the garage and a store there are two tunnels, with these measurements:

| Tunnel | Loss | Latency | Jitter |
| --- | --- | --- | --- |
| `biz-internet` | 3% | 18 ms | 12 ms |
| `lte` | 0.2% | 55 ms | 14 ms |

The policies:

- **voice**: loss ≤ 1%, latency ≤ 150 ms, jitter ≤ 30 ms; preferred `biz-internet`;
- **file copy**: no SLA class; preferred `biz-internet`.

Fill in the blanks.

1. Does `biz-internet` meet the voice class? ____, because ____.
2. Does `lte` meet it? ____.
3. So voice goes over ____.
4. The file copy goes over ____, because ____.
5. With OSPF, and the lowest cost on `biz-internet`, voice would have gone over ____.

<details>
<summary>Feedback</summary>

1. **No**: the **loss** is 3%, above the 1% limit. Latency and jitter are fine, but **all** the limits must be met.
2. **Yes**: 0.2%, 55 ms, and 14 ms are all within the limits.
3. **`lte`**, even though the other one was preferred, and even though its latency is higher: the ear does not notice 55 ms, but it does notice 3% loss.
4. **`biz-internet`**: there are no limits to meet, and the tunnel is up. TCP resends what is lost, although this slows it down.
5. **`biz-internet`**: the line is up, and OSPF does not look at losses.

</details>

Two applications, two paths, at the same moment: with a single routing table, which looks only at the destination, this cannot be done.

**How fast is it?** If a tunnel **dies**, BFD notices within a few seconds. If the line **only gets worse**, the decision is based on averages calculated over a period of time: with the default values the window is long, from ten minutes to an hour. You can shorten it, but the price is more path changes and more work for the routers. It is always worth asking about this detail when a supplier promises “instant” switching.

> **Common mistake · “With SD-WAN, we no longer need QoS”.** These are two different decisions. The application policy chooses **which line**; QoS decides **who goes first** on that line. If both of the store's lines are full, changing path does not help: you still need markings, queues, and shaping (L71), which the Manager can distribute to all the sites.

<a id="q-l72-05"></a>
**Stop and try · Q-L72-05** · *single choice*

In a store with **only one** line, you turn on a policy that requires a maximum loss of 1% for voice. One day the line loses 4%. What can SD-WAN do?

- **A.** Repair the line.
- **B.** Double the bandwidth.
- **C.** Send the voice traffic through the Controller.
- **D.** Report it; but voice stays on that line, because there is no other.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The underlay belongs to the provider.
- **B.** No software increases the bandwidth of a line.
- **C.** The Controller never carries user data.
- **D.** Correct: choosing takes at least two options. The measurements are still valuable for filing a complaint with the provider, with the data to prove it.

</details>

---

<a id="l72_7"></a>
## 72.7 Going out to the Internet from the store

Applications used to live at the central site, and sending everything through it made sense. Today email, documents, and the phone system are on the Internet. It makes sense for each store to go out **directly** through its own line: this is *Direct Internet Access*, **DIA**.

You already did this at Rossi Tires, in [66.8](L66_progetto_finale.md#l66_8): the shop software through the tunnel, everything else straight out with PAT. With SD-WAN, this choice becomes a policy, **per application**: “video calls go straight out; unclassified websites go through the central check first”.

The advantage is obvious: a shorter path, and less traffic on the garage's line. The price is less obvious: **every store becomes a door to the Internet**, and you have to defend it. Five exits need five sets of defenses, all identical and all up to date. There are two ways to do this, and you can combine them:

- put the defenses in the **edge router** (firewall, website filters), configured from the Manager;
- send the traffic to a security service **in the cloud**, which checks it and lets it continue.

The second way, combined with SD-WAN and sold as a single service, has a name you will often hear: **SASE** (*Secure Access Service Edge*, pronounced “sassy”). It usually includes a website filter, a firewall in the cloud, a check on applications, and access for people who work away from the office, granted on the basis of **who you are** and not where you are connected (an approach called *Zero Trust*: nobody is trusted by default). It is a **category** of products, not a protocol: two SASE offers can contain different things, and you have to compare them item by item.

**Segmentation.** The edge routers keep several logical networks separate. Cisco calls each of them a **VPN** here, with a number. Watch out for this word: it is not the VPN of L59. It is more like a VLAN that stretches across the sites, with its **own routing table**. `VPN 0` is reserved for the lines to the providers, `VPN 512` for management, and the others are yours: for example, 10 for work and 40 for guests. Traffic does not pass from one to another unless you decide that it should.

<a id="q-l72-06"></a>
**Stop and try · Q-L72-06** · *scenario*

The supplier suggests: “Let's turn on direct Internet access in all the stores, so traffic to the cloud is faster”. What question do you ask before you sign?

<details>
<summary>Feedback</summary>

“**Who checks** that traffic, now that it no longer goes through the central site?” And then: with which filters, updated by whom, and at what cost per store? Direct access is a good idea when the defenses go with it.

</details>

---

<a id="l72_8"></a>
## 72.8 Is it worth it? The comparison with L59

<a id="t-l72-03"></a>
**Table 72.3 · T-L72-03** · VPNs built by hand and SD-WAN

| | **VPNs of L59 and L66** | **SD-WAN** |
| --- | --- | --- |
| Data encryption | IPsec | IPsec |
| Keys | IKE, for each pair of routers | distributed by the Controller |
| New site | you configure **two** ends | you prepare a template; the other sites learn about it |
| Path selection | destination and cost | also application and measured quality |
| Two lines | usually one active and one idle | all active |
| Management | router by router, or with scripts | one dashboard, with APIs |
| Costs | no subscription; on many Cisco routers, the security license for IPsec (`securityk9`), one per router; hours of work | a subscription for each router, to be renewed when it expires (for Cisco the term is usually 3, 5, or 7 years) |
| Dependencies | none, apart from the providers | central components and a contract with the vendor |
| Skills | the ones you have | the ones you have, **plus** the product |

The first row is the most important one for Marta: SD-WAN is **not** “more encrypted”. The data in transit has the same kind of protection. What changes is the way you **manage** the network.

> **In the real world · The middle way.** There is also **DMVPN**, an older Cisco technology: a star in which the spokes discover each other's addresses and open direct tunnels only when they are needed. It reduces the number of lines you have to write, but it does not offer a dashboard, measurements, or application policies. You will find it in many existing networks.

**The answer for Marta.** You go back to her with a single sheet of paper.

- **Today, three sites.** The shop server is at the garage, so a **star** is enough, and the star is already there. The stores have no reason to talk to each other directly. The VPN is fine.
- **With five sites.** Four connections to the garage, all based on the same template as Rossi Tires: one day of work per site. This is still manageable, and more so if the configurations are generated by Ansible (L62).
- **When to think again.** If there were ten stores; if each one had two lines to make use of; if opening or moving sites became routine; if cloud applications became the heart of the business.

“So the flyer?” “It's a serious product, not a trick. But it solves a problem you don't have yet.” Marta decides to ask for **two quotes** anyway, with the cost over five years, to keep in the folder for the new stores. In the meantime, the sites stay connected as they are.

<a id="ct-l72-01"></a>
**Your turn · CT-L72-01** · three companies, three answers

For each company (all invented), choose between **traditional VPNs** and **SD-WAN**, and give your reasons in two lines.

1. **Peretti & Co.**: two offices, one line each, a single server in the first office.
2. **Lago Pharmacies**: 60 pharmacies, two lines each, almost all applications in the cloud, three openings a year, two technicians in total.
3. **Serra Mill**: four plants with one line each; the other three use the business software hosted at the main one. The owner wants SD-WAN “because it's more secure”.

<details>
<summary>Solution</summary>

1. **VPN**: a single tunnel. With one line per site, there is no path to choose.
2. **SD-WAN**: 60 sites, two lines, direct access to the cloud, frequent openings, and few technicians. Every advantage in Table 72.3 gets used. A full mesh would mean 60 × 59 ÷ 2 = **1,770** pairs of sites.
3. **VPN**: three tunnels in a star. The owner's reason is wrong: the data is encrypted with IPsec in both cases. If the owner wants more security, the money is better spent elsewhere: updates, MFA, tested backups.

If you answered differently, check that your reasons mention at least one of these: number of sites, number of lines, how often things change, where the applications are.

</details>

<a id="q-l72-07"></a>
**Stop and try · Q-L72-07** · *true or false, with reasons*

“If we move to SD-WAN, we can cancel the providers' lines.”

<details>
<summary>Feedback</summary>

**False.** The overlay needs the underlay: without lines, there is nothing to build the tunnels on. What you can do is replace an expensive dedicated line with one or two ordinary Internet lines, accepting that on the Internet nobody guarantees the quality.

</details>

---

<a id="l72_9"></a>
## 72.9 Live, on paper

Packet Tracer does not have the SD-WAN components. To try them for real, search for “SD-WAN” among the **free labs you can reserve** on Cisco DevNet (*Sandbox*): the catalog changes, and there may not be one when you look. The alternative is Cisco Modeling Labs, with suitable images and licenses. You do the two activities below with a pencil, and they train the part that matters.

<a id="a-l72-01"></a>
**Activity · A-L72-01** · reading an edge router

This is a made-up example: Marta's network **if** it moved to SD-WAN. You are on `R-TIRES`.

```
R-TIRES# show sdwan control connections
PEER     PEER  PEER          SITE  …
TYPE     PROT  SYSTEM IP     ID    …  LOCAL COLOR   STATE  UPTIME
--------------------------------------------------------------------
vsmart   dtls  10.255.0.3    100   …  biz-internet  up     12:03:11:40
vmanage  dtls  10.255.0.1    100   …  biz-internet  up     12:03:11:38
```

```
R-TIRES# show sdwan bfd sessions
                                                              DETECT  TX
             SITE         REMOTE TLOC      DST PUBLIC         MULTI-  INTERVAL
SYSTEM IP    ID    STATE  COLOR            IP              …  PLIER   (msec)    UPTIME       TRANSITIONS
--------------------------------------------------------------------------------------------------------
10.255.0.11  1     up     biz-internet     198.51.100.37   …  7       1000      12:03:10:02  0
10.255.0.12  1     down   public-internet  198.51.100.201  …  7       1000      NA           4
10.255.0.21  2     up     biz-internet     192.0.2.130     …  7       1000      3:01:22:47   1
```

Answer these questions:

1. Which central components are connected, by their **new** names? Why is the third one missing?
2. Which sites and lines do the three BFD rows correspond to? (The garage is site 1, with R1 on line A and R2 on line B; the body shop is site 2.)
3. Can Rossi Tires still reach the garage?
4. Does anything strike you about the tunnel to the body shop? Compare it with the L66 project.
5. How long does it take for a silent tunnel to be declared `down`?

<details>
<summary>What to expect</summary>

1. `vsmart` is the **Controller**, `vmanage` the **Manager**. The Validator (`vbond`) is not there because the edge router talks to it only at the beginning, to prove its identity; then that connection is closed. This is not a fault.
2. The first: garage, `R1`, line A. The second: garage, `R2`, line B, **down**, after four state changes. The third: body shop, through its Internet line.
3. **Yes**, through R1: one tunnel out of two is enough. But there is no backup anymore, and four transitions tell you that line B is unstable. Open a ticket with provider B **before** you need that line.
4. It is **direct**, from the store to the body shop, and nobody configured it: a full mesh is the default behavior. In the L66 project, that traffic went through the garage. If you do not want this tunnel, you forbid it with a policy.
5. 7 × 1000 ms = about **7 seconds**.

</details>

<a id="a-l72-02"></a>
**Activity · A-L72-02** · Marta's policies, on a sheet of paper

Imagine five sites, and two lines in every store: `biz-internet` (fiber) and `lte` (mobile network, billed by usage). Write a table with one row per application: **shop software** (the server is at the garage), **voice** (the phone system is on the Internet), **evening photo copy** to the garage, **customer Wi-Fi**. The columns: where it goes out (tunnel or direct Internet), preferred line, what happens if the preferred line is not good enough.

**Version without instructions.** Redo the table for a store that, instead of fiber, has two mobile lines from two different carriers.

<details>
<summary>What to expect</summary>

A reasonable solution:

| Application | Exit | Preferred | If it is not good enough |
| --- | --- | --- | --- |
| Shop software | tunnel to the garage | `biz-internet` | moves to `lte`: without the shop software, the store stops |
| Voice | direct Internet | `biz-internet`, with limits of 1%, 150 ms, 30 ms | moves to `lte`: it uses very little data (L71) |
| Photo copy | tunnel | `biz-internet` | **waits**: on a line billed by usage, it would cost too much |
| Customer Wi-Fi | direct Internet, separate network | `biz-internet` | stops: it is not an essential service |

The point you should not miss is the last column: when resources are short, a good policy also says **who stops**. A note about voice: the phone system is on the Internet, so there is no tunnel to measure with BFD. For cloud applications, the products use special probes (in Cisco, *Cloud OnRamp for SaaS*) or a simpler rule.

In the second version, both lines are billed by usage: the photo copy has to be reduced or moved to another time, and for voice the measurements really matter, because the quality of the two mobile networks changes during the day.

</details>

---

<a id="l72_10"></a>
## 72.10 Explain it in your own words

<a id="e-l72-01"></a>
**Explain it in your own words · E-L72-01** · *open answer*

Marta asks you: “In a few words: what is this SD-WAN, and why don't we get it right away?” Answer her in 6–8 lines, explaining any acronym you use.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the lines are still the providers' lines;
- explains the central management: new sites are added from a dashboard;
- mentions choosing the line based on the type of traffic and the measured quality;
- justifies the “not yet” with **her** numbers, not with a general opinion;
- says when to think again.

**Example:** “So far, I have built every connection between the sites myself, one encrypted tunnel at a time. With this technology, a central system creates the tunnels and manages them: you switch on the new store's router and it connects by itself to all the others. It also measures the lines all the time, and sends the phone calls over the one that is doing better at that moment. But the lines stay the same and you still pay for them, and on top of that there is a subscription for every site. With three stores that talk only to the garage, you wouldn't get your money's worth. If we reach about ten, with two lines each, we'll talk about it again: we already have the quotes.”

</details>

---

<a id="l72_r2"></a>
## Summary

- A WAN built by hand has limits that grow with the number of sites: router-by-router configuration, **n(n−1)/2** tunnels in a full mesh, long detours in a star, paths chosen without looking at the application, idle backups.
- **Underlay**: the providers' lines. **Overlay**: the logical network of tunnels, which is yours. SD-WAN manages the overlay and cannot do without the underlay.
- Cisco Catalyst SD-WAN: **Validator** (vBond, orchestration), **Manager** (vManage, management), **Controller** (vSmart, control), **edge routers** (data).
- User data goes **from edge to edge**. If the central components do not answer, the traffic keeps flowing, but you cannot change anything.
- A new site: identity, configuration, routes and keys with **OMP**, IPsec tunnels measured by **BFD**. A **TLOC** is system IP + color + encapsulation.
- **Application-aware routing**: each type of traffic uses a line that meets its **SLA class**. It does not replace QoS: one chooses the path, the other the order in the queue.
- **DIA**: direct Internet access from the site, with defenses that must go with it. **SASE**: SD-WAN and security from the cloud, as a service.
- It is worth it with many sites, several lines, frequent changes, and applications in the cloud. With a few sites in a star, the VPNs of L59 are enough, and the encryption is IPsec in both cases.

---

<a id="l72_v"></a>
## 72.11 Lesson quiz

Eleven questions; the last four review L59, L61, L39, and L70. Note how sure you are of each answer, then check in section 72.12.

<a id="v-l72-01"></a>
### V-L72-01 · calculation

A company has 12 sites in a full mesh. How many tunnels? How many more tunnels do you need to add the thirteenth site?

<a id="v-l72-02"></a>
### V-L72-02 · matching

| Component | Job |
| --- | --- |
| 1. Validator | a. distributes routes, keys, and policies with OMP |
| 2. Manager | b. forwards and encrypts the site's traffic |
| 3. Controller | c. verifies the identity of new arrivals and introduces them to the others |
| 4. Edge router | d. provides the dashboard for configuring and observing |

<a id="v-l72-03"></a>
### V-L72-03 · single choice

Which statement describes the overlay?

- **A.** It is the logical network of tunnels between the sites, on top of the providers' lines.
- **B.** It is the main provider's fiber.
- **C.** It is the backup line, used when the first one fails.
- **D.** It is the connection between the technician and the Manager.

<a id="v-l72-04"></a>
### V-L72-04 · multiple choice (more than one correct answer)

A tunnel has 0.5% loss, 170 ms of latency, and 10 ms of jitter. The SLA class for voice allows 1%, 150 ms, and 30 ms. A second tunnel has 0.8%, 60 ms, and 25 ms. Which statements are true? Select all the correct answers.

- **A.** The first tunnel does not meet the class, because of its latency.
- **B.** The second tunnel meets the class.
- **C.** The first one is preferable, because it loses less.
- **D.** Voice goes over the second tunnel.
- **E.** The first tunnel is shut down for all applications.

<a id="v-l72-05"></a>
### V-L72-05 · find the mistake

A colleague writes in a report: “With SD-WAN, all the traffic between the sites goes through the Controller, which decrypts it, checks it, and forwards it. The Controller must therefore be sized for the sum of all the lines.” Correct it.

<a id="v-l72-06"></a>
### V-L72-06 · single choice

Which three elements identify a TLOC?

- **A.** MAC address, VLAN, port number
- **B.** AS, router ID, cost
- **C.** Site name, provider, bandwidth
- **D.** System IP, color, encapsulation

<a id="v-l72-07"></a>
### V-L72-07 · open answer

A store has two lines, both full at peak times, and the phone calls are choppy. Why is application-aware routing not enough by itself? What do you add?

<a id="v-l72-08"></a>
### V-L72-08 · review L59 · single choice

The shop software's traffic travels in an IPsec VPN with ESP in tunnel mode. What can someone see if they intercept the packets along the way, on the Internet?

- **A.** The PCs' private addresses and the content.
- **B.** The PCs' private addresses, but not the content.
- **C.** Only the public addresses of the two routers, and encrypted data.
- **D.** Nothing: packets in a tunnel are invisible.

<a id="v-l72-09"></a>
### V-L72-09 · review L61 · single choice

A script asks the Manager for the list of sites, with an HTTPS request, and receives JSON. What is that type of interface called?

- **A.** Northbound
- **B.** Southbound
- **C.** Underlay
- **D.** Console

<a id="v-l72-10"></a>
### V-L72-10 · review L39 · true or false, with reasons

“If a link loses 3% of its packets, OSPF raises its cost and moves the traffic.”

<a id="v-l72-11"></a>
### V-L72-11 · review L70 · scenario

The garage has two lines, A and B. A colleague says: “With SD-WAN we would have two active providers for the tunnels, so we need BGP”. Is the colleague right?

---

<a id="l72_s"></a>
## 72.12 Explained solutions

<a id="s-v-l72-01"></a>
### Solution V-L72-01

12 × 11 ÷ 2 = **66** tunnels. The thirteenth site needs **12** more, one to each existing site (13 × 12 ÷ 2 = 78, that is, 66 + 12). Reread [72.2](#l72_2).

<a id="s-v-l72-02"></a>
### Solution V-L72-02

**1–c, 2–d, 3–a, 4–b.** Reread [72.4](#l72_4).

<a id="s-v-l72-03"></a>
### Solution V-L72-03

**Correct answer: A.**

- **A.** Correct.
- **B.** The fiber is underlay.
- **C.** The backup line is underlay too; the overlay can use both lines at the same time.
- **D.** This is management traffic.

Reread [72.3](#l72_3).

<a id="s-v-l72-04"></a>
### Solution V-L72-04

**Correct answers: A, B, D.**

- **A.** Correct: 170 ms is above 150.
- **B.** Correct: 0.8%, 60 ms, and 25 ms are all within the limits.
- **C.** Exceeding just one limit is enough to fail the class; the lower loss does not make up for it.
- **D.** Correct: it is the only one that meets the class.
- **E.** It stays up: applications with different limits, or with no limits, can use it.

Reread [72.6](#l72_6).

<a id="s-v-l72-05"></a>
### Solution V-L72-05

The Controller works in the **control** plane: it distributes routes, keys, and policies. User data travels encrypted **from edge router to edge router**, and the Controller does not see it. So you size the Controller for the number of sites and routes, not for the bandwidth; it is the edge routers that must be able to handle the encryption. Reread [72.4](#l72_4).

<a id="s-v-l72-06"></a>
### Solution V-L72-06

**Correct answer: D.**

- **A.** These are Layer 2 elements of a local network.
- **B.** These belong to BGP and OSPF.
- **C.** This is useful information for your notebook, not an identifier used by the protocol.
- **D.** Correct: which router it is, on which line, with which type of tunnel.

Reread [72.5](#l72_5).

<a id="s-v-l72-07"></a>
### Solution V-L72-07

Application-aware routing can only choose **between** the lines, and here neither of them is free: loss and delay affect both. You need **QoS** on each line: shaping to just below the real speed, and a priority queue for voice. If the lines are full all day, you also need more bandwidth or less traffic. Reread the common mistake in [72.6](#l72_6) and [71.7 in L71](L71_qos.md#l71_7).

<a id="s-v-l72-08"></a>
### Solution V-L72-08

**Correct answer: C.**

- **A.** This would happen with a tunnel without encryption, such as GRE by itself.
- **B.** In tunnel mode the original header, with the PCs' addresses, is encrypted too.
- **C.** Correct.
- **D.** The packets can be seen, and anyone can note how many there are and when they pass: it is the content that is unreadable.

Reread [59.4 in L59](L59_vpn_ipsec.md#l59_4).

<a id="s-v-l72-09"></a>
### Solution V-L72-09

**Correct answer: A.**

- **A.** Correct: from application to controller, usually REST with JSON.
- **B.** The southbound interface is between the controller and the devices.
- **C.** The underlay is the transport, not an interface for programs.
- **D.** The console is physical access to a single device.

Reread [61.4 in L61](L61_gestione_rete.md#l61_4).

<a id="s-v-l72-10"></a>
### Solution V-L72-10

**False.** The OSPF cost depends on the configured **bandwidth** or on a value set by hand, not on the measured quality. As long as enough Hellos get through to keep the *dead interval* from expiring, the neighbor relationship stays up and the path does not change. This is one of the limits listed in 72.2. Reread [39.3 in L39](L39_ospf.md#l39_3) and [39.5](L39_ospf.md#l39_5).

<a id="s-v-l72-11"></a>
### Solution V-L72-11

**No.** The tunnels start from each line with that line's public address, and for this all you need is two addresses and one default route per provider. BGP is for those who advertise their **own** block of addresses to the Internet, reachable through both providers: the garage does not have one and does not host any public services. Reread [70.11 in L70](L70_bgp.md#l70_11).

---

<a id="l72_k"></a>
## 72.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L72-01 | Tunnels in a full mesh of n sites? | n(n−1)/2: 5 sites 10, 20 sites 190 |
| K-L72-02 | Underlay and overlay? | The providers' lines; the logical network of tunnels built on top |
| K-L72-03 | What is the Validator (vBond)? | Orchestration: authenticates new arrivals and introduces them to the others |
| K-L72-04 | What is the Manager (vManage)? | Management: dashboard, templates, software, statistics, APIs |
| K-L72-05 | What is the Controller (vSmart)? | Control: distributes routes, keys, and policies with OMP |
| K-L72-06 | Where does user data travel? | Only between the edge routers, in IPsec; never through the central components |
| K-L72-07 | What is a TLOC? | System IP + color + encapsulation: the point where a site attaches to a line |
| K-L72-08 | What is BFD for in the tunnels? | Detecting failures (about 7 s) and measuring loss, latency, and jitter |
| K-L72-09 | SLA class? | The limits for loss, latency, and jitter that a line must meet for an application |
| K-L72-10 | DIA and SASE? | Direct Internet access from the site; SD-WAN and security from the cloud as a single service |
| K-L72-11 | When is SD-WAN worth it? | Many sites, several lines, frequent changes, applications in the cloud |

---

<a id="l72_f"></a>
## Lesson sources

- Cisco, *Cisco Catalyst SD-WAN Terminologies* (current and previous names of the components): `https://www.cisco.com/c/en/us/td/docs/routers/sdwan/terminology/sd-wan-terminologies.html`, accessed December 20, 2026.
- Cisco, *Cisco Catalyst SD-WAN Getting Started Guide* and *Design Guide* (onboarding, OMP, TLOCs, colors, VPN 0 and 512, recovery after losing the Controllers).
- Cisco, *Understand BFD Protocol Relationship with App-Aware Routing* (Hellos every second, ten-minute windows, multiplier 6), document 221604. Default BFD multiplier per color, 7: Cisco *Network as Code* documentation, BFD template.
- Cisco, *Policies Configuration Guide, Cisco IOS XE Catalyst SD-WAN Release 17.x* (*application-aware routing*, SLA classes) and *Cloud OnRamp Configuration Guide*, same release.
- Cisco, *Policies Configuration Guide for vEdge Routers, Releases 19.1, 19.2, and 19.3*, “Data Policy” chapter (preferring a color without an SLA class): <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/vedge/policies-book/data-policies.html>.
- NIST, SP 800-207, *Zero Trust Architecture*, 2020.
- Costs in Table 72.3: Cisco, *Cisco 1000 Series Integrated Services Routers Ordering Guide* (IPsec is in the security package, not in the base one): <https://www.cisco.com/c/en/us/products/collateral/routers/1000-series-integrated-services-routers-isr/1kseries-integrated-services-routers-guide.html>; Cisco, *Cisco DNA Software for SD-WAN and Routing Ordering Guide* (terms of 3, 5, and 7 years): <https://www.cisco.com/c/en/us/products/collateral/software/dna-subscription-routing/guide-c07-740642.html>.

The outputs in 72.9 are reconstructed, with fewer columns, and describe a hypothetical network. The two planned stores, Peretti & Co., Lago Pharmacies, and Serra Mill are invented. Product names, licenses, and compatible models change often: they must be checked again before publication.

---

[← Lesson 71 · QoS: setting priorities](L71_qos.md) · [Contents](../README.md#contents) · [Lesson 73 · Security beyond ACLs →](L73_sicurezza_avanzata.md)
