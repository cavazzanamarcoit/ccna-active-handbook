<a id="l61"></a>
# Lesson 61 · Ways of managing a network

*Part IX · The modern network*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural break is after section 61.4. |
| **You need** | Notebook and calculator. Packet Tracer for A-L61-01; the Linux VM from A-L60-02 for A-L61-02. |
| **Before this lesson** | [L60 Hypervisors, VMs, and containers](L60_virtualizzazione.md) and, for the management protocols, [L25](L25_configurazione_base_ssh.md#l25_6) (SSH), [L46](L46_syslog_ntp.md#l46_4) (syslog), [L47](L47_snmp.md#l47_2) (SNMP), and [L48](L48_configurazioni_software.md#l48_4) (configuration backups). |
| **CCNA v2.0 exam** | 5.3: describe the approaches to network management (device-based, cloud-based, controller-based, automation-based, infrastructure as code). |

**By the end of this lesson, you will be able to:**

1. describe **device-based** management and recognize when it stops being enough;
2. tell apart the **data plane**, the **control plane**, and the **management plane**;
3. explain the **controller**-based architecture (SDN) and the **northbound** and **southbound APIs**, with Catalyst Center as an example;
4. describe **cloud-based** management and its trade-offs;
5. tell **automation** apart from **infrastructure as code**, and choose the right approach for a network of 3 switches or of 300.

---

<a id="l61_1"></a>
## 61.1 Today's problem: three switches or three hundred

The shop software has been moved to its VM. With that done, the technician sits down with you and Marta.

> “Until today, we have made every change like this: we connect to a switch with SSH, type the commands, check, save, and move on to the next one. With three switches and three routers, that works very well. But next week I'm starting a job for another customer, **Valli Supermarkets**: a hundred stores, three switches per store. Three hundred switches. If I do it my usual way, I'll never get to the end of it.”

Marta, practical as always: “And what changes for us?” Good question. Today you will compare five ways of managing a network, and you will see why the right one for the garage is not the right one for Valli Supermarkets, and vice versa.

Valli Supermarkets is an **invented case**: it will come back in this lesson and in the next one.

<a id="l61_p"></a>
### Take a guess

<a id="p-l61-01"></a>
**Take a guess · P-L61-01** · *prediction*

A manual change takes about 5 minutes per switch, counting the connection, the commands, the check, and the save. How long does it take to make it on all 300 switches of Valli Supermarkets, without breaks?

- **A.** About 2 and a half hours.
- **B.** About 25 hours.
- **C.** About 250 hours.
- **D.** About 5 hours, because the stores are all the same.

<a id="p-l61-02"></a>
**Take a guess · P-L61-02** · *prediction*

In a network managed by a **controller**, what actually forwards the users' frames and packets?

- **A.** The switches and routers, as before.
- **B.** The controller: all the traffic goes through it.
- **C.** The vendor's cloud.
- **D.** The server that runs the automation scripts.

You will find the answers in sections 61.2 and 61.4.

<a id="l61_r"></a>
### What you need to know already

<a id="r-l61-01"></a>
**Quick check · R-L61-01**

Which protocol, and which port, do you use to connect securely to the CLI of a switch at the garage? Why not Telnet?

<details>
<summary>Feedback</summary>

**SSH**, on port **TCP 22**. Telnet (port 23) sends everything **in plaintext**, passwords included. Reread [22.5 in L22](L22_tcp_udp.md#l22_5) and [25.6 in L25](L25_configurazione_base_ssh.md#l25_6).

</details>

<a id="r-l61-02"></a>
**Quick check · R-L61-02**

In SNMP, what is the *manager* and what is the *agent*?

<details>
<summary>Feedback</summary>

The **manager** is the monitoring program (at the garage it runs on `SRV-MGMT`) that sends queries and receives notifications; the **agent** is the piece of software inside each device that responds and sends the notifications. Reread [47.2 in L47](L47_snmp.md#l47_2).

</details>

---

<a id="l61_2"></a>
## 61.2 One device at a time

The first approach is the one you have been using since Part IV: **device-based** management. Each device has its own configuration, and you change it by connecting to that device, one after another: through the **console** when it is new, then with **SSH** to the **CLI**; sometimes with a small web interface, if the device has one. The supporting tools are the ones from Part VI: syslog for the messages, SNMP for the status, and the configuration backups copied to `SRV-MGMT`.

It works, and it is how every technician learns. But it has three limits that grow with the number of devices:

- **time**: every change is repeated on every device;
- **mistakes**: if you type the same thing by hand three hundred times, sooner or later you get a line wrong;
- **configuration drift**: devices that should be identical slowly become different, because someone made a quick fix on just one of them and did not write it down.

Here is the answer to **P-L61-01**: it is **B**. 300 × 5 minutes = 1,500 minutes = **25 hours** of work, that is, more than three full working days. **A** is the figure for 30 switches, **C** for 3,000. **D** mixes up two things: identical stores make the change **repeatable**, but by hand you still have to repeat it 300 times. It is precisely because the stores are identical that the change is a good fit for automation.

<a id="es-l61-01"></a>
**Worked example · ES-L61-01** · counting the mistakes

Suppose that a careful person gets a manual change wrong **one time in a hundred** (a typo, the wrong interface, a forgotten save).

| | Garage (3 switches) | Valli Supermarkets (300 switches) |
| --- | --- | --- |
| Time, at 5 minutes per switch | 15 minutes | 25 hours |
| Expected mistakes (1 in 100) | 0.03 | 3 |
| Probability of at least one mistake: 1 − 0.99ⁿ | 1 − 0.99³ ≈ **3%** | 1 − 0.99³⁰⁰ ≈ **95%** |

**The reasoning:** the probability that **one** change succeeds is 0.99; the probability that **all** *n* of them succeed is 0.99 multiplied by itself *n* times; what is left is the probability that at least one goes wrong. At the garage a mistake is rare, and you notice it right away. At Valli Supermarkets it is almost certain, and you also have to **find** which of the 300 switches it is hiding in.

> **Common mistake.** Thinking that automation is only about saving time. The biggest gain is often **consistency**: the same change, written once and checked once, applied in the same way everywhere. It is true that automation can also repeat a mistake 300 times: that is why you try it on a few devices first (you will see this in L62).

---

<a id="l61_3"></a>
## 61.3 Three planes: data, control, management

To understand what a controller changes, you first need to look inside a device and separate three “jobs”, which are called **planes**.

<a id="t-l61-01"></a>
**Table 61.1 · T-L61-01** · the three planes of a device

| Plane | What it does | Examples | Pace |
| --- | --- | --- | --- |
| **Data plane** (or *forwarding plane*) | forwards the users' frames and packets, using tables that are already prepared | forwarding with the MAC address table and the routing table, applying ACLs and NAT, adding and removing 802.1Q tags | millions of times per second, often in hardware |
| **Control plane** | **decides** the paths by talking to the other devices, and prepares the tables for the data plane | OSPF, STP, LACP, ARP | continuous, but much slower |
| **Management plane** | lets people and programs **configure** and **observe** the device | SSH, console, SNMP, syslog, APIs | when someone or something uses it |

An analogy: in a delivery company, the **trucks** are the data plane (they carry the goods, following the instructions), the **route planning office** is the control plane (it decides the routes and updates the instructions), and the **head office** is the management plane (it sets the rules and reads the reports). The analogy stops here: in a traditional device all three are **in the same box**, and each box makes its own decisions.

Not all tables, however, are built by the control plane. OSPF fills the **routing table**; STP does not write addresses, it decides which ports may forward. The **MAC address table**, on the other hand, fills up on its own in the data plane: the switch learns the MAC addresses from the frames it receives (L12), without asking its neighbors anything.

<a id="f-l61-01"></a>
**Figure 61.1**

![A switch divided into three layers. The management plane receives the configuration over SSH and the SNMP requests; the control plane talks to the neighboring devices with protocols such as OSPF and STP and fills the routing table; the data plane uses the tables to forward user traffic at high speed, and learns MAC addresses from the frames it receives.](../figure/L61/F-L61-01.svg)

The three planes inside a device: management configures, control builds the routing table, data forwards (and learns the MAC addresses from the frames).

<a id="q-l61-01"></a>
**Stop and try · Q-L61-01** · *matching*

Match each activity to its plane.

| Activity | Plane |
| --- | --- |
| 1. A router exchanges OSPF Hello messages with its neighbor | a. Data |
| 2. A switch forwards a frame to the port shown in the MAC address table | b. Control |
| 3. `SRV-MGMT` receives a syslog message from `SW2-STOREROOM` | c. Management |

<details>
<summary>Feedback</summary>

**1–b, 2–a, 3–c.** OSPF builds the table (control); forwarding uses it (data); syslog is for the people who manage the network (management).

</details>

---

<a id="l61_4"></a>
## 61.4 The controller and software-defined networking

The idea behind **software-defined networking** (**SDN**) is simple to state: instead of letting each box decide for itself, you add a **controller**, a central piece of software (usually on a server or a VM) that sees the whole network and **decides and configures for everyone**.

Here is the answer to **P-L61-02**: it is **A**. With a controller you centralize **management** and, partly or completely, **control**; but the **data plane** stays in the switches and routers. User traffic keeps going through them, at their speed (**B** is wrong: a controller that forwarded all the traffic would be a bottleneck, and a controller failure would stop the network). The cloud (**C**) and the script server (**D**) manage, but they do not forward.

A controller-based architecture has three layers and two programming interfaces, the **APIs** (*Application Programming Interface*: a well-defined way for one program to ask another program for something).

- **Application layer**: the programs that use or manage the network: a monitoring dashboard, a script, a ticketing system, an AI assistant.
- **Control layer**: the **controller**.
- **Infrastructure layer**: the devices, that is, switches, routers, and access points.
- **Northbound API** (it points north, toward the top of the drawing): between the applications and the controller. It is usually a **REST API**: the applications send HTTPS requests and receive responses in **JSON**, a format you will learn to read in L62. Example: “give me the list of devices with their software version”.
- **Southbound API** (it points south, toward the bottom): between the controller and the devices. Here you find protocols such as **SSH** with the CLI, **SNMP**, **NETCONF**, and **RESTCONF** (the last two were created so that a program can read and change the configuration as data: you will see them again in L74), and, in “pure” SDN architectures, **OpenFlow**.

<a id="f-l61-02"></a>
**Figure 61.2**

![Three-layer architecture. At the top, the applications, which talk to the controller through the northbound API, usually REST with JSON data. In the center, the controller, which configures and controls the devices below it through the southbound API, with protocols such as SSH, SNMP, NETCONF, and RESTCONF. At the bottom, the devices, which keep forwarding user traffic even if the controller cannot be reached.](../figure/L61/F-L61-02.svg)

The controller-based architecture: the applications talk to the controller through the northbound API; the controller talks to the devices through the southbound API; user traffic stays in the devices.

**A concrete example: Catalyst Center.** Cisco's controller for enterprise networks is called **Cisco Catalyst Center**; until 2023 it was called **Cisco DNA Center**, and you will still find both names in documents and questions. It runs on a dedicated server or on a VM and, among other things, it does the following:

- **discovery and inventory**: it finds the devices (with CDP, LLDP, or IP address ranges) and keeps a list of them, with models and versions;
- **software management**: you mark a version as “approved” (the *golden image*), and the controller installs it on many devices;
- **configuration templates**: a configuration written once, with variables, and applied to many devices;
- **monitoring** (*assurance*): the health of devices, clients, and applications, with suggestions for solving problems;
- **policies**: you tell the controller **what** you want (“guests cannot see the servers”), and it translates that into configurations. This is the idea of **intent-based networking**.

You have already seen a controller, a smaller and more specialized one: `WLC-GARAGE`, the **wireless controller** that manages the garage's access points ([50.3 in L50](L50_architetture_wireless.md#l50_3)). The idea of centralized management is the same, applied only to Wi-Fi. There is one difference, though: with APs in *local* mode, as at the garage, the **data** of the Wi-Fi clients also goes through the controller, inside the CAPWAP tunnel. If the controller stops and there is no backup controller, the Wi-Fi stops too. With FlexConnect, on the other hand, the data can leave directly from the AP ([50.4 in L50](L50_architetture_wireless.md#l50_4)).

> **Under the hood · “Pure” SDN and Cisco's SDN.** In the original proposal (with OpenFlow), the controller takes over the **whole** control plane: the switches no longer calculate anything, they only carry out the forwarding rules that the controller writes into their tables. Many commercial solutions, including Cisco's, mainly centralize **management and policies**, and leave the devices their own control protocols (OSPF, STP…), sometimes with another network layer built on top (an *overlay*: you will see one with SD-WAN in L72). On the exam, the principle is what counts: the controller sees the whole network and talks in two directions.

<a id="q-l61-02"></a>
**Stop and try · Q-L61-02** · *single choice*

A script sends Catalyst Center an HTTPS request for the list of switches with their software version, and receives the response in JSON. Which interface is it using?

- **A.** The southbound API.
- **B.** The data plane.
- **C.** The northbound API.
- **D.** The console of the switches.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The southbound API is between the controller and the devices: it is how the controller collected those versions, not what the script is using.
- **B.** The data plane forwards user traffic: it does not answer questions.
- **C.** Correct: application ↔ controller, usually REST with JSON.
- **D.** The script does not touch the switches: it talks only to the controller.

</details>

> **Break.** If you need one, stop here. When you come back, answer these: what are the three planes? What does the northbound API connect, and what does the southbound API connect?

---

<a id="l61_5"></a>
## 61.5 Cloud-based management

A controller has to be installed, updated, protected, and kept running, and you need someone who knows how to do all that. **Cloud-based** management removes this part: the “controller” is a service run by the vendor, on the Internet, and you use it through a web **dashboard**, from anywhere.

This is how it typically works:

1. the new device arrives at the store still in its box; its serial number is already registered in the dashboard, in the right network;
2. someone connects it to power and to the Internet line: the device connects **by itself** to the vendor's cloud, over an encrypted connection that starts **from the inside toward the outside** (so you do not need to open inbound ports in the firewall to let the cloud in);
3. it downloads the configuration prepared for it and starts working (*zero-touch provisioning*: nobody has to configure it on site);
4. from then on, it sends its status, statistics, and alerts to the cloud, and receives changes from it.

Cisco's best-known example is **Meraki**: switches, access points, firewalls, and cameras, all managed from a single web dashboard. Cisco is working to bring cloud management and Catalyst Center management closer together: product names and features are changing, so always check the current situation.

<a id="t-l61-02"></a>
**Table 61.2 · T-L61-02** · strengths and limits of cloud-based management

| Strengths | Limits |
| --- | --- |
| no management server to install and update | you need the Internet to **manage**: without the line, you cannot make changes from the dashboard or see up-to-date statistics |
| new devices go into service without a technician on site | a subscription for each device, often required for the device to work |
| one dashboard for all the sites, from anywhere | the management data (status, statistics, client names) is stored by the vendor: you need to consider whether that is acceptable |
| software updates scheduled from the dashboard | less freedom than the CLI: you can do only what the dashboard offers |

One point you must not get wrong: if the Internet line goes down, the devices **keep forwarding** local traffic with the configuration they have. You lose the **management**, not the network: here too, the data plane stays in the devices.

<a id="q-l61-03"></a>
**Stop and try · Q-L61-03** · *true or false*

“With cloud-based management, if the store loses its Internet connection, the switches stop letting the store's PCs and tills communicate with each other.”

<details>
<summary>Feedback</summary>

**False.** The cloud manages; forwarding stays in the switches, with the configuration they have already received. The store can no longer change the configuration from the dashboard or see up-to-date statistics there and, of course, it loses the services on the Internet, but the local network keeps working.

</details>

---

<a id="l61_6"></a>
## 61.6 Automation

With **automation-based** management, a program does the repetitive work you would do by hand: connecting to the devices, sending commands, reading the output, comparing. The tools range from a **script** (for example in Python, which you will see in L74, beyond the exam) to **configuration management** tools such as **Ansible**, which you will use in L62: there, you write the work in a text file called a **playbook**.

For Valli Supermarkets, an automated change becomes:

1. write the change **once**, in a file;
2. try it on **one** or two test switches;
3. run it on all of them: the program works on several switches **in parallel**;
4. read the summary: which switches changed, which were already right, and which returned an error.

The 25 hours become an hour of preparation and a few minutes of execution; and the program never “skips a line” because it is tired.

There are two styles of automation.

- **Imperative**: you state **the steps**. “Connect, enter configuration mode, type `vlan 50`, exit, save.” If you run it twice, it repeats the steps twice.
- **Declarative**: you describe **the final state** you want. “On this switch, VLAN 50 must exist, with the name VOICE.” The tool works out what is missing and does only that: if the VLAN is already there, it does nothing.

The declarative style brings with it a valuable property, **idempotency**: applying the same thing once, twice, or ten times always gives the same result, with no harm done. You will see how it works in L62.

---

<a id="l61_7"></a>
## 61.7 Infrastructure as code

The last step is more a change of habits than a change of tools. With **Infrastructure as Code** (**IaC**), the configuration you want for the network **lives in text files**, treated the way programmers treat their code:

- the files describe **the desired state** (declarative style): which VLANs, which ports, which syslog servers;
- they are kept in a **version control** system (usually **Git**): every change has an author, a date, and a reason, and you can go back;
- a change is **proposed**, a colleague **reviews** it, and only then does a program **apply** it, always in the same way, sometimes after automatic tests (this chain is called a *pipeline*);
- the files are the **source of truth**: if a switch differs from what the files say, it is the switch that is wrong. You can check for **drift** at regular intervals and correct it.

Here is a fragment, to give you an idea: a file that **describes** the VLANs of the office switch, without saying how to configure them. You will learn the syntax (YAML) in L62.

```yaml
switch: SW1-OFFICE
vlan:
  - id: 10
    name: OFFICE
  - id: 99
    name: MGMT
```

The difference to remember: **automation** means using programs to do the work, even just once (“run these commands on all of them”). **Infrastructure as code** is a way of working in which the **versioned description** is the truth, and automation is the means of applying it. Typical tools: Ansible, Terraform, and the controllers themselves, which you can often drive through their APIs.

<a id="q-l61-04"></a>
**Stop and try · Q-L61-04** · *single choice*

Which situation describes **infrastructure as code**, and not just automation?

- **A.** The technician runs a script once, and it saves the configurations of the 300 switches to a server.
- **B.** The switches download their configuration from the cloud service's web dashboard.
- **C.** The technician configures the switches with the CLI and copies the commands into a text document.
- **D.** Each store's VLANs are described in files kept in Git; every change is reviewed, and a tool applies it to all the switches.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** This is useful automation, but there is no versioned description of the desired state.
- **B.** This is cloud-based management: the source of truth is the dashboard, not versioned files.
- **C.** This is device-based management, with a bit of documentation.
- **D.** Correct: declarative description, versions, review, automatic application.

</details>

---

<a id="l61_8"></a>
## 61.8 Five approaches, one choice

Here are the five approaches side by side, from the most manual to the most “written down”.

<a id="t-l61-03"></a>
**Table 61.3 · T-L61-03** · the management approaches compared

| Approach | Where the configuration is decided | Typical tool | Good for | Main limit |
| --- | --- | --- | --- | --- |
| **Device-based** | in each device, by hand | CLI over console and SSH | a few devices, tests, faults | time, mistakes, drift |
| **Cloud-based** | in the vendor's dashboard | Meraki | many sites without technicians, little in-house experience | Internet and subscription, less freedom |
| **Controller-based** | in the controller, on site | Catalyst Center, wireless controller | large enterprise networks, common policies | cost and the skills to run the controller |
| **Automation-based** | in scripts and playbooks | Python, Ansible | many similar devices, repeated changes | you need to know how to write and test the automation |
| **Infrastructure as code** | in versioned files, the source of truth | Git + Ansible or Terraform | teams, frequent changes, audits | discipline: no changes “by hand” |

They do not exclude one another. A company can have switches managed by a controller, which in turn is driven by scripts through the northbound API, with the configurations described in files kept in Git. And the CLI is always there: when something really breaks, you connect to the switch.

<a id="f-l61-03"></a>
**Figure 61.3**

![An arrow with five management approaches: device-based, cloud-based, controller-based, automation-based, infrastructure as code. Rossi's Garage, with 3 switches, is toward the left; Valli Supermarkets, with 300 switches, toward the right.](../figure/L61/F-L61-03.svg)

The range of management approaches, from the technician at the keyboard to the configuration written as code.

<a id="cg-l61-01"></a>
**Guided case · CG-L61-01** · 3 switches and 300 switches

Complete the technician's reasoning.

1. **Rossi's Garage**, 3 switches and 3 routers, a technician who knows them one by one, rare changes. Main approach: **____**. But it is already worth **saving the configurations** and starting to write the recurring changes in a **____** (L62), because the network will grow (third site in L66).
2. **Valli Supermarkets**, 300 switches in 100 stores, no technicians in the stores, a small central IT office. To put a new store into service without sending anyone: **____**, or a controller with automatic provisioning. For changes that are the same everywhere: **____**, better still with the files kept in **____**.
3. In both cases, when a switch no longer responds, the local technician connects through the **____**.

<details>
<summary>Feedback</summary>

1. **Device-based** (CLI with SSH); write the changes in an Ansible **playbook**.
2. **Cloud-based management** (or a controller); **automation** (for example Ansible), better still with the files kept in **Git**, that is, as code.
3. **Console** (or SSH, if the switch can still be reached): the CLI is still the tool of last resort.

</details>

<a id="ct-l61-01"></a>
**Your turn · CT-L61-01** · the firm with two offices

An architecture firm (an invented case) has two offices in two cities, with 2 switches and 4 access points in each, and no IT staff of its own; the IT company it relies on is 200 km away. The firm wants to add a third office next year. Propose a management approach and explain your choice in 4–5 lines, giving at least one strength and one limit.

<details>
<summary>Solution</summary>

A reasonable proposal is **cloud-based management**: few devices per office, no technician on site, and the IT company far away. The IT company registers the devices in the dashboard, the firm connects them to power and to the Internet line, and the configuration arrives by itself; the third office is added in the same way. The IT company sees all the offices from a single dashboard. **Limits:** a subscription for each device and, without the Internet, management stops (but the local network does not). An on-site controller would be too much for 18 devices; the CLI alone would force the IT company to travel or to connect to one device after another. An answer such as “device-based, over a VPN, plus some automation” is also defensible, if it says clearly that it requires an experienced IT company.

</details>

---

<a id="l61_9"></a>
## 61.9 Lab

<a id="a-l61-01"></a>
**Activity · A-L61-01** · a controller in Packet Tracer

Packet Tracer includes a simplified **Network Controller**, inspired by Cisco's controllers: it discovers the devices, shows the topology, and offers a small northbound API. It is not Catalyst Center, but it shows the idea well. The menu items may change between versions of Packet Tracer.

Start from the lab in A-L60-01 (with `SW1-OFFICE` and the SVI `192.168.10.226` in VLAN 99).

1. On `SW1-OFFICE`, prepare the access that the controller will use, as in L25: a local user, an *enable secret*, SSH, and the VTY lines with `login local`. For example, `username admin privilege 15 secret Example-Only-Lab-1` and `enable secret Example-Only-Lab-2` (example passwords, only for the lab).
2. Add a **Network Controller** (it is among the *End Devices*), check in the *Physical* tab that it is **powered on**, and connect one of its interfaces to a port of `SW1-OFFICE` that is an access port in **VLAN 99**. Give it the address `192.168.10.238/28` (valid **only in the lab**: in the real network, `.237` and `.238` belong to the two routers, which are not here).
3. Connect a PC to VLAN 99 (`PC-ADMIN`, `192.168.10.237/28`) and open its *Web Browser* at the address `http://192.168.10.238`. The first time you open it, create the controller's administrator account (use an example password here too).
4. In the menu, open *Provisioning → Credentials* and create the **credentials**: the username and password from step 1, the *enable password*, and a description, which will help you recognize them. Then go to *Provisioning → Discovery → + Discovery*: type **CDP**, any name you like, address `0.0.0.0` (here it means that you are not pointing to a specific device), and the credentials you just created. If the fields in your version are different, or the CDP discovery finds nothing, choose an address range that includes `192.168.10.226`.
5. Look at the list of devices and at the **topology**.

<details>
<summary>What to expect</summary>

After a few minutes “in progress”, `SW1-OFFICE` appears among the managed devices, with its address and its status; in the topology you see the switch and its neighbors, if the discovery reached them. The controller used the **credentials** to connect to the switch: this is the **southbound** API in action. The browser on `PC-ADMIN`, on the other hand, is an application that talks to the controller from above.

If the discovery fails, there are three typical causes: the controller cannot reach the switch (try a ping from `PC-ADMIN` to `.226`), the credentials are wrong (the *enable password* matters too), or SSH access is not configured on the VTY lines. A real controller runs into the same kind of fault.

</details>

<a id="a-l61-02"></a>
**Activity · A-L61-02** · the configuration under version control

On your Linux VM (A-L60-02), you will try the heart of infrastructure as code: keeping a configuration file in Git and seeing every change.

```
user@labvm:~$ sudo apt install git
user@labvm:~$ mkdir garage-network && cd garage-network
user@labvm:~/garage-network$ git init
user@labvm:~/garage-network$ git config user.name "Your name"
user@labvm:~/garage-network$ git config user.email "you@example.com"
```

1. With an editor (for example `nano vlan.yml`), write the file from section 61.7 and save it.
2. Record the first version: `git add vlan.yml` and then `git commit -m "VLANs of SW1-OFFICE"`.
3. Add VLAN 20 STOREROOM to the file, save it, and type `git diff`.
4. Record the second version with a message that explains the reason, then look at the history with `git log --oneline`.

<details>
<summary>What to expect</summary>

`git diff` shows some header lines, a few nearby lines that have not changed, which give you the context, and the added lines, marked with a `+` (a removed line would have a `-`): this is exactly what a colleague would review before the change is applied. `git log --oneline` shows two lines, one per version, each with a short code and your message. With `git checkout <code> -- vlan.yml` you could bring the file back to how it was in the first version. You have not configured any switch: you have prepared a small **source of truth**, of the kind that a tool like Ansible (L62) can apply to the devices.

</details>

---

<a id="l61_10"></a>
## 61.10 Explain it in your own words

<a id="e-l61-01"></a>
**Explain it in your own words · E-L61-01** · *open answer*

Answer Marta's question from 61.1 (“And what changes for us?”) in 5–7 lines, without any unexplained acronyms. Compare the garage with Valli Supermarkets.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that for the garage the current way (one switch at a time) is still fine, because there are only a few devices;
- explains why it does not work with 300 switches (time, mistakes, devices that become different);
- names at least one alternative (controller, cloud, automation) and one step that is useful for the garage too.

**Example:** “For us, not much changes for now: we have six devices, counting switches and routers, and the technician knows them one by one, so configuring them by hand is still the simplest way. For Valli Supermarkets it is different: making the same change by hand on three hundred switches means days of work and, almost certainly, a few mistakes. There, it makes sense to write the change once and have a program apply it, or to manage everything from a central dashboard. But we too will start writing the changes we repeat in a file, so that when the third site arrives, we will be ready.”

</details>

---

<a id="l61_r2"></a>
## Summary

- **Device-based**: CLI over console and SSH, one device at a time. Simple, but time, mistakes, and **drift** grow with the number of devices (300 × 5 min = 25 h; with 1 mistake in 100, at least one mistake is almost certain).
- Three **planes**: **data** (forwarding with the tables), **control** (OSPF, STP, LACP: decides the paths and fills the routing table; MAC addresses are learned from the frames, in the data plane), **management** (SSH, SNMP, syslog, APIs).
- **Controller / SDN**: management (and partly control) is centralized; the data plane stays in the devices. **Northbound API**: applications ↔ controller (REST, JSON). **Southbound API**: controller ↔ devices (SSH, SNMP, NETCONF, RESTCONF, OpenFlow). Example: **Catalyst Center** (formerly DNA Center).
- **Cloud**: the vendor's web dashboard (Meraki), devices that connect by themselves, and new devices in service without a technician; without the Internet you lose the management, not the local network.
- **Automation**: programs that do the repetitive work (scripts, Ansible). **Imperative** (the steps) and **declarative** (the final state, idempotent).
- **Infrastructure as code**: desired state in versioned files (Git), review, automatic application, source of truth.

---

<a id="l61_v"></a>
## 61.11 Lesson quiz

Twelve questions; the last four review L60, L22, L46, and L47. Write down how sure you are of each answer, then check in section 61.12.

<a id="v-l61-01"></a>
### V-L61-01 · single choice

Which protocol belongs to the control plane?

- **A.** SSH
- **B.** SNMP
- **C.** Syslog
- **D.** OSPF

<a id="v-l61-02"></a>
### V-L61-02 · matching

Match each interface to the two ends it connects.

| Interface | Connects |
| --- | --- |
| 1. Northbound API | a. controller and network devices |
| 2. Southbound API | b. technician and a single device |
| 3. CLI over SSH, without a controller | c. applications and controller |

<a id="v-l61-03"></a>
### V-L61-03 · true or false, with reasons

“In a controller-based network, if the controller fails, the users' PCs can no longer communicate with each other.”

<a id="v-l61-04"></a>
### V-L61-04 · multiple choice (more than one correct answer)

Which of these are typical features of cloud-based management? Select all the correct answers.

- **A.** The devices connect by themselves to the vendor's service.
- **B.** You need a controller installed at every site.
- **C.** A new device can get its configuration without a technician on site.
- **D.** You manage the network from a web dashboard that you can reach from anywhere.
- **E.** Without the Internet, the switches stop forwarding local traffic.

<a id="v-l61-05"></a>
### V-L61-05 · calculation

A chain of stores has 120 switches. A manual change takes 4 minutes per switch. How many hours does it take? With one mistake every 200 changes, how many mistakes do you expect?

<a id="v-l61-06"></a>
### V-L61-06 · single choice

Which sentence describes the **declarative** style?

- **A.** “Enter configuration mode, type `vlan 50`, type `name VOICE`, exit, save.”
- **B.** “VLAN 50 must exist on the switch, with the name VOICE.”
- **C.** “Connect through the console and copy the configuration from a file.”
- **D.** “Repeat the commands until the switch returns an error.”

<a id="v-l61-07"></a>
### V-L61-07 · put in order

Put in order the steps of a change made with infrastructure as code.

- **A.** A tool applies the change to all the devices.
- **B.** You edit the file that describes the desired state.
- **C.** A colleague reviews the proposed change.
- **D.** You record the change in Git and propose it to your colleagues.
- **E.** You check that the devices match the description.

<a id="v-l61-08"></a>
### V-L61-08 · scenario

In a company with 40 switches, the technician discovers that 6 switches still have an old syslog server configured, although all of them should be identical. What is this phenomenon called, and which two approaches from this lesson prevent it or bring it to light?

<a id="v-l61-09"></a>
### V-L61-09 · review L60 · single choice

A company's controller runs as a VM on a type 1 host. What is between the controller's VM and the hardware?

- **A.** Only the hypervisor.
- **B.** The hypervisor and a general-purpose operating system such as Windows.
- **C.** The container runtime.
- **D.** Nothing: the VM uses the hardware directly.

<a id="v-l61-10"></a>
### V-L61-10 · review L22 · single choice

A northbound REST API is used with HTTPS requests. Which transport protocol and default port does it use?

- **A.** UDP 443
- **B.** TCP 443
- **C.** TCP 22
- **D.** UDP 161

<a id="v-l61-11"></a>
### V-L61-11 · review L46 · single choice

`SW3-GARAGE` sends syslog messages to `SRV-MGMT`. Which plane does this belong to?

- **A.** Data
- **B.** Control
- **C.** Management
- **D.** None: syslog has nothing to do with network devices

<a id="v-l61-12"></a>
### V-L61-12 · review L47 · scenario

Every few minutes, Catalyst Center needs to know the load on the interfaces of 300 switches. Which protocol, among those you studied in Part VI, can it use on the southbound API, and what acts as the *agent*?

---

<a id="l61_s"></a>
## 61.12 Explained solutions

<a id="s-v-l61-01"></a>
### Solution V-L61-01

**Correct answer: D.**

- **A.** SSH is used for configuring: management plane.
- **B.** SNMP is used for observing and managing: management plane.
- **C.** Syslog carries messages to the people who manage the network: management plane.
- **D.** Correct: OSPF exchanges information with its neighbors to build the routing table.

Reread [61.3](#l61_3).

<a id="s-v-l61-02"></a>
### Solution V-L61-02

**1–c, 2–a, 3–b.** Reread [61.4](#l61_4).

<a id="s-v-l61-03"></a>
### Solution V-L61-03

**False.** The data plane stays in the devices: switches and routers keep forwarding with the tables and configurations they have. Until the controller comes back, you lose centralized management and the ability to make changes from it. The exception is Wi-Fi with APs in *local* mode: there, the clients' data goes through the controller. Reread [61.4](#l61_4).

<a id="s-v-l61-04"></a>
### Solution V-L61-04

**Correct answers: A, C, D.**

- **A.** Correct: the connection starts from the device toward the cloud.
- **B.** The “controller” is the vendor's service: you do not need one on site.
- **C.** Correct: this is zero-touch provisioning.
- **D.** Correct.
- **E.** Without the Internet you lose the management, not local forwarding.

Reread [61.5](#l61_5).

<a id="s-v-l61-05"></a>
### Solution V-L61-05

120 × 4 = 480 minutes = **8 hours**. Expected mistakes: 120 ÷ 200 = **0.6**, that is, on average a little more than one mistake every two rounds of changes like this one: the probability of making at least one is 1 − (199/200)¹²⁰ ≈ 45%. Reread [ES-L61-01](#es-l61-01).

<a id="s-v-l61-06"></a>
### Solution V-L61-06

**Correct answer: B.**

- **A.** This is a list of steps: imperative style.
- **B.** Correct: it describes the final state, not how to get there.
- **C.** This too is a step to carry out, by hand.
- **D.** This is a bad idea in any style.

Reread [61.6](#l61_6).

<a id="s-v-l61-07"></a>
### Solution V-L61-07

**Correct order: B, D, C, A, E.** You edit the file, you record it and propose it, a colleague reviews it, the tool applies it, and you check. The key point is that the review comes **before** the change is applied: no change reaches the devices without going through Git and a second pair of eyes. Reread [61.7](#l61_7).

<a id="s-v-l61-08"></a>
### Solution V-L61-08

It is **configuration drift**. The approaches that prevent it are **infrastructure as code** (a source of truth and a regular comparison between files and devices) and **automation** (the same change applied to all the devices, instead of by hand on some of them). A **controller** or the **cloud**, with configurations based on templates, reduces it too. Reread [61.2](#l61_2) and [61.7](#l61_7).

<a id="s-v-l61-09"></a>
### Solution V-L61-09

**Correct answer: A.**

- **A.** Correct: a type 1 hypervisor sits directly on the hardware.
- **B.** This describes a type 2 hypervisor.
- **C.** The runtime is for containers, not for VMs.
- **D.** Without a hypervisor there would be no VM.

Reread [60.3 in L60](L60_virtualizzazione.md#l60_3).

<a id="s-v-l61-10"></a>
### Solution V-L61-10

**Correct answer: B.**

- **A.** Traditional HTTPS uses TCP (UDP 443 is HTTP/3 over QUIC, a special case).
- **B.** Correct.
- **C.** This is SSH.
- **D.** This is SNMP.

Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l61-11"></a>
### Solution V-L61-11

**Correct answer: C.**

- **A.** The message is not user traffic.
- **B.** Syslog is not used to build forwarding tables.
- **C.** Correct: it is for the people who manage the network.
- **D.** Syslog is exactly how the devices report what is happening.

Reread [46.4 in L46](L46_syslog_ntp.md#l46_4) and [61.3](#l61_3).

<a id="s-v-l61-12"></a>
### Solution V-L61-12

**SNMP**: the controller acts as the *manager* and regularly queries (*polling*) the SNMP **agents** that run inside each switch. Alternatively, more modern protocols can be used (NETCONF, telemetry), but for the exam SNMP is enough. Reread [47.2 in L47](L47_snmp.md#l47_2).

---

<a id="l61_k"></a>
## 61.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L61-01 | The five management approaches (5.3)? | Device-based, cloud-based, controller-based, automation-based, infrastructure as code |
| K-L61-02 | The three planes, with an example of each? | Data (forwarding), control (OSPF, STP), management (SSH, SNMP) |
| K-L61-03 | Northbound API? | Between applications and controller; usually REST with JSON |
| K-L61-04 | Southbound API? | Between controller and devices; SSH/CLI, SNMP, NETCONF, RESTCONF, OpenFlow |
| K-L61-05 | With a controller, what stays in the devices? | The data plane (forwarding) |
| K-L61-06 | Current name of Cisco DNA Center? | Cisco Catalyst Center |
| K-L61-07 | Cloud-based management without the Internet? | You lose the management; the local network keeps forwarding |
| K-L61-08 | Imperative and declarative? | The steps to carry out; the final state you want |
| K-L61-09 | What is idempotency? | Applying the same thing several times gives the same result, with no harm done |
| K-L61-10 | Infrastructure as code in one sentence? | Desired state in versioned files, reviewed and applied by tools: the source of truth |

---

<a id="l61_f"></a>
## Lesson sources

- Cisco, official exam topics for 200-301 v2.0: objective 5.3.
- Open Networking Foundation, *Software-Defined Networking: The New Norm for Networks*, white paper, 2012 (three-layer architecture, northbound and southbound) (the year does not appear on the page).
- RFC 7426, *Software-Defined Networking (SDN): Layers and Architecture Terminology*, 2015 (control, forwarding, and management planes).
- RFC 6241 (NETCONF) and RFC 8040 (RESTCONF).
- Cisco, **Catalyst Center** documentation (formerly DNA Center): platform overview and Intent API; the developer page points out that the two names refer to the same product (API 3.1.6; as of December 2026 the name is unchanged and versions 2.3.7 and 3.x are listed).
- Cisco Meraki, documentation on how devices connect to the cloud and how they behave without a connection (Cisco is unifying cloud and on-premises management).
- Cisco Meraki, *Trust* (without a connection, usage statistics stay in the device and reach the cloud when the line comes back): <https://www.cisco.com/site/us/en/about/corporate-strategy-office/acquisitions/meraki/trust.html>.
- Cisco Packet Tracer, online help: *Configuring Network Controllers*, https://tutorials.ptnetacad.net/help/default/config_NetworkControllers.htm; Cisco Networking Academy, Packet Tracer activity *Manage and Configure Your Network Using a Network Controller*, from the course on netacad.com. → source not yet confirmed.
- Git documentation (`git init`, `git diff`, `git log`).

Valli Supermarkets and the architecture firm are invented cases. The error rate of “1 in 100” and the 5 minutes per switch are teaching assumptions, not measurements. The addresses `192.168.10.237` and `.238` used in A-L61-01 are valid only in the lab.

---

[← Lesson 60 · Hypervisors, VMs, and containers](L60_virtualizzazione.md) · [Contents](../README.md#contents) · [Lesson 62 · Structured data and Ansible →](L62_ansible.md)
