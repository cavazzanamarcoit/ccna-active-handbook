<a id="l60"></a>
# Lesson 60 · Hypervisors, VMs, and containers

*Part IX · The modern network*

| | |
| --- | --- |
| **Time** | About an hour and three quarters, labs included. The natural break is after section 60.5. |
| **You need** | Packet Tracer for activity A-L60-01. For A-L60-02, a virtualization program on your computer (for example VirtualBox) and the image of a Linux distribution: this is the **Linux VM** you will use throughout Part IX. |
| **Before this lesson** | [L29 Connecting the network edge](L29_bordo_rete.md#l29_7) (ports toward virtualized hosts), [L28 802.1Q trunks](L28_trunk.md#l28_5), [L12 How a switch learns and forwards](L12_switch.md) and, for the protections on the port, [L58 DHCP snooping, DAI, and RA guard](L58_snooping_dai.md#l58_6). |
| **CCNA v2.0 exam** | 1.2 (role and functions of hypervisors, virtual machines, and containers) and 2.2.d (switch ports toward virtualized hosts). |

**By the end of this lesson, you will be able to:**

1. explain what a **hypervisor** does and tell **type 1** from **type 2**;
2. describe a **virtual machine** (VM) and its virtual resources, including its network card;
3. explain how VMs reach the network through the **vSwitch**, and why the switch port toward the host is often an **802.1Q trunk**;
4. describe a **container** (image, runtime, isolation, shared kernel) and compare it with a VM;
5. classify a service as **IaaS**, **PaaS**, or **SaaS**, and tell public, private, and hybrid clouds apart.

---

<a id="l60_1"></a>
## 60.1 Today's problem: the aging server

The shop server, `192.168.10.170` in VLAN 10, is the same small server the technician installed in L13. Since then its address has changed, it has been moved into a VLAN, and it has been given a name in DNS (`shopapp.rossisgarage.example`), but inside it is still the same machine: a disk that is starting to give warnings, an expired warranty, and a software supplier announcing a new version of the shop software “that needs more memory”.

Marta has two quotes in front of her.

> “The first is a new server, just like the old one but more powerful. The second is an even bigger server. The technician calls it a ‘virtualization host’ and says it can hold the shop software and ‘other machines, when we need them’. It costs a bit more. What exactly am I buying?”

The technician asks you to prepare the answer for Marta and, while you are at it, to think about what changes on the switch port where the new server will be connected.

<a id="l60_p"></a>
### Take a guess

<a id="p-l60-01"></a>
**Take a guess · P-L60-01** · *prediction*

The virtualization host will run two things that are in different VLANs: the shop software VM (VLAN 10, OFFICE) and the management interface of the host itself (VLAN 99, MGMT). The host has a single cable to `SW1-OFFICE`. How should that switch port be configured?

- **A.** As an access port in VLAN 10, just like for the old server.
- **B.** As an 802.1Q trunk that carries VLANs 10 and 99.
- **C.** As an access port in VLAN 99, because it is the management VLAN.
- **D.** It does not matter: VMs do not use VLANs.

<a id="p-l60-02"></a>
**Take a guess · P-L60-02** · *prediction*

A Linux server is running three **containers**, that is, three programs that are packaged and isolated from one another. What do they share, with one another and with the server? (The **kernel** is the core of an operating system: the part that talks to the hardware and divides the processor and memory among the programs.)

- **A.** Nothing: each one has its own complete operating system, kernel included.
- **B.** Only the hardware, through a hypervisor.
- **C.** The same IP address and the same ports, always.
- **D.** The kernel of the server's operating system.

You will find the answers in sections 60.5 and 60.6.

<a id="l60_r"></a>
### What you need to know already

<a id="r-l60-01"></a>
**Quick check · R-L60-01**

On an 802.1Q trunk, how does the switch at the other end know which VLAN a frame belongs to? And what happens to frames in the native VLAN?

<details>
<summary>Feedback</summary>

Each frame carries a 4-byte 802.1Q **tag** with the VLAN number. Frames in the **native VLAN**, however, travel **untagged**. At the garage the native VLAN is 999, which has no hosts. Reread [28.3 and 28.4 in L28](L28_trunk.md#l28_3).

</details>

<a id="r-l60-02"></a>
**Quick check · R-L60-02**

Which field of the frame does a switch use to learn where a device is? What happens if there are several devices behind a single port?

<details>
<summary>Feedback</summary>

The **source MAC address**: the switch associates it with the port the frame came in on. If there are several devices behind a port (for example an unmanaged switch), the MAC address table will have **several entries with the same port**. Reread [12.2 in L12](L12_switch.md#l12_2).

</details>

<a id="r-l60-03"></a>
**Quick check · R-L60-03**

What is the difference between an **on-premises** service and a service **in the cloud**?

<details>
<summary>Feedback</summary>

On-premises: the servers belong to the company and sit on its own premises. Cloud: the services run on a provider's servers, you reach them over the Internet, and you pay for what you use or by subscription. Reread [8.6 in L08](L08_dispositivi_e_topologie.md#l08_6).

</details>

---

<a id="l60_2"></a>
## 60.2 From the physical server to the virtual server

Start with something the technician often points out: **the shop server does very little work**. For most of the day its processor is almost idle, its memory is only half full, and its disk serves just a few requests from the PCs. This is normal: you buy a server that can handle the busiest moment, and the rest of the time it waits.

Now imagine having three services like this: the shop software, a backup server, and maybe one day a server for the cameras. With one physical server per service you buy three boxes, three power supplies, and three warranties, and all three spend most of their time waiting. **Virtualization** turns the problem around: you buy **one** powerful machine and **divide** it into several simulated computers, each with its own operating system.

Two new terms:

- **Virtual machine** (**VM**): a complete computer made of software. It has a virtual processor (**vCPU**), virtual memory, a **virtual disk** (actually a large file on the host's disk), and one or more **virtual network cards** (**vNIC**, *virtual network interface card*). Inside it runs a normal operating system, called the **guest**, which usually does not notice that it is in a VM.
- **Hypervisor**: the software that creates the VMs, divides the real resources (processor, memory, disk, network cards) among them, and keeps them **isolated**: one VM cannot read another VM's memory. The physical machine that runs it is called the **host**.

What Marta gains, in practice:

| Advantage | What it means for the garage |
| --- | --- |
| **Consolidation** | several services on a single physical server: less hardware, less electricity, less space |
| **Snapshots** | before updating the shop software you “freeze” the state of the VM; if the update goes wrong, you go back in a few minutes |
| **Hardware independence** | when the host gets old, the VM moves to a new host **just as it is**, with the same system, the same programs, and the same IP address |
| **Isolation** | a program or system that crashes in one VM does not stop the others. Malware, however, can still spread from one VM to another **over the network** or through a shared folder, just as it can between two real computers |
| **Speed** | a new VM is created in minutes, without waiting for a delivery |

And what she does **not** gain: if the host breaks, **all** the VMs running on it stop. If you put many eggs in one basket, you need a strong basket (redundant disks, dual power supplies) and good **backups**. Larger companies use at least **two** hosts, so that the VMs of one can restart on the other.

> **Common mistake.** Thinking that a snapshot is a backup. The snapshot sits **on the same disk** of the host: if the host fails, you lose the VM and its snapshots together. A snapshot is for going back after a change, not for surviving a failure.

<a id="f-l60-01"></a>
**Figure 60.1**

![Three lightly used physical servers are replaced by a single host. On the host's hardware runs the hypervisor, which runs three virtual machines, each with its own operating system and its own service. If the host's hardware fails, all three stop.](../figure/L60/F-L60-01.svg)

On the left, three physical servers that do little work; on the right, a single host that, thanks to the hypervisor, runs three virtual machines.

<a id="q-l60-01"></a>
**Stop and try · Q-L60-01** · *single choice*

From the host's point of view, what is a virtual machine's disk, usually?

- **A.** A physical disk reserved for that VM, installed in the host.
- **B.** A part of the host's RAM.
- **C.** One or more files on the host's disk (or storage).
- **D.** A disk in the cloud, in every case.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** It can be done, but it is not the rule: usually many VMs share the same physical disks.
- **B.** RAM is emptied when the power goes off: a virtual disk has to survive.
- **C.** Correct: for the VM it is a disk; for the host it is a file (or a volume) that can be copied, moved, or captured in a snapshot.
- **D.** The garage's VMs will be on the host, on site: the cloud is an option, not a requirement (60.8).

</details>

---

<a id="l60_3"></a>
## 60.3 Type 1 and type 2 hypervisors

Hypervisors fall into two families, depending on **where** they sit.

**Type 1** (*bare metal*). The hypervisor is installed **directly on the hardware**, in place of a normal operating system. It is the one that talks to the processor, memory, and network cards. There is nothing underneath it and almost nothing around it: you manage it remotely, with a web interface or a dedicated program. It is the choice for servers and data centers. Examples: **VMware ESXi** (from version 9, the vendor has gone back to calling it **ESX**), **Microsoft Hyper-V**, **KVM** (built into the Linux kernel, and used for example by Proxmox VE), **Xen**.

**Type 2** (*hosted*). The hypervisor is a **program** that runs **on top of a normal operating system** (Windows, macOS, Linux), like any other program. It is handy for people who study or develop software: you install it on your laptop and create VMs while you keep using the computer. However, every request from the VM also goes through the underlying operating system, and that costs a little performance. Examples: **Oracle VirtualBox**, **VMware Workstation**, **Parallels Desktop**.

<a id="t-l60-01"></a>
**Table 60.1 · T-L60-01** · the two types of hypervisor

| | Type 1 (*bare metal*) | Type 2 (*hosted*) |
| --- | --- | --- |
| Where it is installed | directly on the hardware | on top of an operating system |
| Layers between VM and hardware | hypervisor | hypervisor + the host's operating system |
| Typical use | servers, data centers, cloud | PCs and laptops: study, testing, development |
| Performance | better | slightly lower |
| Examples | ESXi, Hyper-V, KVM, Xen | VirtualBox, VMware Workstation, Parallels |

The host the technician is proposing to Marta will have a **type 1** hypervisor: it is a server that will do nothing but host VMs. The Linux VM that you will install in activity A-L60-02, on the other hand, will run on a **type 2** hypervisor, on top of your computer's operating system.

> **In the real world · The blurry boundaries.** Some products do not fit neatly in the table. **KVM** is a module of the Linux kernel: Linux itself becomes the hypervisor, and it is usually classified as type 1 even though “there is an operating system underneath”. **Hyper-V** is enabled from within Windows, but once it is on it places itself underneath Windows, which in turn becomes a kind of privileged VM: it is type 1. What matters on the exam is the idea (on the hardware, or on top of an operating system), not the debate about borderline cases. Product names and licenses change often too: always check the current terms before you choose.

<a id="q-l60-02"></a>
**Stop and try · Q-L60-02** · *single choice*

A colleague installs VirtualBox on their Windows laptop and creates a Linux VM in it to practice. What type of hypervisor are they using, and what is between the VM and the hardware?

- **A.** Type 2; between the VM and the hardware there are VirtualBox and Windows.
- **B.** Type 1; between the VM and the hardware there is only VirtualBox.
- **C.** Type 2; between the VM and the hardware there is only Windows.
- **D.** Type 1; between the VM and the hardware there are VirtualBox and Windows.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: this is the typical type 2 case, with the host's operating system in between.
- **B.** VirtualBox is not installed on bare metal: it is a program inside Windows.
- **C.** Without the hypervisor, nothing would create the VM: Windows alone does not run another operating system.
- **D.** If there is an operating system under the hypervisor, it matches the definition of type 2.

</details>

---

<a id="l60_4"></a>
## 60.4 The network inside the host: vNICs and the vSwitch

A VM has a virtual network card, the **vNIC**. To the guest system it is an ordinary Ethernet card: it has a **MAC address**, it gets an IP address, and it sends and receives frames. But where does the cable go?

It goes to a **virtual switch** (**vSwitch**), a program inside the hypervisor that behaves like a Layer 2 switch: it knows the MAC addresses of the vNICs (depending on the product, it learns them from the frames, as in L12, or the hypervisor tells it what they are), and it forwards frames between the VMs and to the outside. The vSwitch leaves the host through one or more of the host's **physical network cards**, which act as the **uplink** to the real switch.

There are three consequences, all important for anyone who manages the network.

1. **The vSwitch knows about VLANs.** Each VM connects to a **port group** (the name varies by product) that has a VLAN number. It is the equivalent of `switchport access vlan` for a virtual port. When a frame from the VM leaves through the uplink, the vSwitch adds the **802.1Q tag** of that VLAN.
2. **Traffic between two VMs on the same host and in the same VLAN never leaves the host.** The vSwitch delivers it directly, in memory. The physical switch does not see it: nothing in the port counters, nothing in captures on the switch. If you have to diagnose a problem between two VMs, look inside the host **too**.
3. **Many MAC addresses appear behind a single port of the physical switch**: the host's and those of all the VMs. Remember R-L60-02? It is like having a switch behind the port, and that is exactly what is there.

The hypervisor makes up the MAC addresses of the vNICs, usually with a prefix of its own. Many use **locally administered** MAC addresses, where the second bit from the right in the first byte is 1 (L11): for example, KVM uses the prefix `52:54:00` by default, and `0x52` = `0101 0010` has exactly that bit set. VMware, on the other hand, uses a registered prefix, `00:50:56`, and VirtualBox uses `08:00:27`. (VMware also has a second prefix, `00:0C:29`: an ESXi host uses it, for example, when it generates MAC addresses by itself, without vCenter.) Recognizing them in a MAC address table is a useful clue: “there is a virtual machine behind this port”.

<a id="f-l60-02"></a>
**Figure 60.2**

![In host HV1, the shop software VM and the host's management interface are connected to two port groups of a vSwitch, in VLANs 10 and 99. The vSwitch leaves the host through a physical card connected to port Fa0/5 of SW1-OFFICE, configured as an 802.1Q trunk. Frames from the VMs get the tag of their VLAN when they leave the host. Traffic between two VMs on the same host and in the same VLAN stays inside the vSwitch.](../figure/L60/F-L60-02.svg)

Inside the host, the VMs' vNICs connect to the vSwitch; the vSwitch leaves the host over an 802.1Q trunk to `SW1-OFFICE`.

<a id="q-l60-03"></a>
**Stop and try · Q-L60-03** · *multiple choice (more than one correct answer)*

Two VMs on the same host, both in VLAN 10, exchange a file. Which statements are true? Select all the correct answers.

- **A.** The vSwitch delivers the frames from one VM to the other without sending them out of the host.
- **B.** The counters on the `SW1-OFFICE` port toward the host go up accordingly.
- **C.** A capture on the physical switch does not show that exchange.
- **D.** The traffic must go through the router, because the VMs are different machines.
- **E.** The vSwitch knows the MAC addresses of the two vNICs.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: same VLAN, same vSwitch, direct delivery.
- **B.** The exchange never touches the cable: the counters of the physical port do not change.
- **C.** Correct, and it is a classic troubleshooting trap.
- **D.** You need the router between **different** VLANs (L36): here the VLAN is the same.
- **E.** Correct: like every switch, the vSwitch forwards by MAC address; it learned the vNICs' addresses from the frames or got them from the hypervisor.

</details>

---

<a id="l60_5"></a>
## 60.5 The cable to the host: an 802.1Q trunk

Marta chooses the second quote. The technician installs the host, names it **`HV1`**, and creates the shop software VM on it; then the old server's system is transferred into the VM. The VM keeps **the same address**, `192.168.10.170/27`, in VLAN 10: for the office PCs nothing changes, not even the name in DNS.

The host, however, also has a **management interface** of its own, the one the technician uses to administer it from a browser. By the garage's rules, everything used to manage the network belongs in VLAN 99: the technician gives it `192.168.10.233/28`, gateway `192.168.10.225`. (This is the address the technician's laptop used on the test bench in L25; it is free now.)

So **two VLANs** travel on the cable between the host and `SW1-OFFICE`. Here is the answer to **P-L60-01**: it is **B**, an **802.1Q trunk** that carries VLANs 10 and 99. With an access port in VLAN 10 (**A**), the VM would work, but the host's management interface would end up in the wrong VLAN, or would be cut off; with an access port in VLAN 99 (**C**) the opposite would happen, and the shop software would disappear for the whole office. And VMs certainly do use VLANs (**D**): it is the vSwitch that puts the right tag on every frame.

The host takes the old server's place on the switch too: port 5 of `SW1-OFFICE`, until yesterday an **access** port in VLAN 10 (T-L29-04 in [L29](L29_bordo_rete.md#l29_8)). The technician makes the change in the evening, with the shop software stopped. On the real switch the port is called `GigabitEthernet1/0/5`; in Packet Tracer, with the 2960, it is `FastEthernet0/5`, and that is the name we use here. It is a port toward a **host**, not toward another switch: the configuration builds on what you saw in L28 and L29.

```
SW1-OFFICE(config)#interface FastEthernet0/5
SW1-OFFICE(config-if)#description HV1 trunk VLAN 10 and 99
SW1-OFFICE(config-if)#switchport mode trunk
SW1-OFFICE(config-if)#switchport trunk native vlan 999
SW1-OFFICE(config-if)#switchport trunk allowed vlan 10,99
SW1-OFFICE(config-if)#switchport nonegotiate
SW1-OFFICE(config-if)#spanning-tree portfast trunk
SW1-OFFICE(config-if)#no shutdown
```

Line by line:

- `switchport mode trunk` and `switchport nonegotiate`: the port is always a trunk. The hypervisor does not speak DTP (the protocol two Cisco switches use to negotiate a trunk), so there is no point in sending it those messages.
- `switchport trunk native vlan 999`: the garage's rule for all trunks (L28). The VLANs the host needs all travel tagged; no useful frame goes through the native VLAN. With the Wi-Fi controller in L50 the choice was different (native VLAN 99), because that device sends its own management traffic **untagged**: the native VLAN must always match on both ends, so agree on it with whoever manages the other end.
- `switchport trunk allowed vlan 10,99`: **only** the VLANs the host needs. The principle is the same as always: do not let traffic reach a device that does not need it. The day a VM in VLAN 20 arrives on the host, you will add that VLAN with `switchport trunk allowed vlan add 20`.
- `spanning-tree portfast trunk`: at the other end there is no switch that could create a loop, but a host; the port can go straight to forwarding (PortFast, L31). The exact form of the command varies between IOS versions: on some it is `spanning-tree portfast edge trunk`.

**What about the protections from Part VIII?** When you change the device behind a protected port, you have to recheck the protections, one by one.

- **DAI** ([58.6 in L58](L58_snooping_dai.md#l58_6)): **it must be updated**. In VLAN 10 the switch checks every ARP message, and the ACL `STATIC-OFFICE` says that `192.168.10.170` is at the MAC address of the **old server** (`00d8.61a4.0170`). The VM's vNIC has a new MAC address: its ARP messages would be dropped, and the shop software would disappear even though it has the same IP address. The technician changes the entry during the same maintenance work (on the real switch: Packet Tracer does not have ARP ACLs):

```
SW1-OFFICE(config)#arp access-list STATIC-OFFICE
SW1-OFFICE(config-arp-nacl)#no permit ip host 192.168.10.170 mac host 00d8.61a4.0170
SW1-OFFICE(config-arp-nacl)#permit ip host 192.168.10.170 mac host 5254.0012.a170
```

- **DHCP snooping**: nothing to do. `Fa0/5` stays **untrusted**, as it should: there is no DHCP server behind it. If one day a VM turned one on by mistake, its replies would be dropped. The port stays untrusted for DAI too.
- **VLAN 99**: snooping and DAI are not enabled there (58.5 and 58.6), so the static address of `HV1` does not need any entries in the ARP ACL.
- **Port security** (L57): it is not configured on `Fa0/5`. If it were, with a maximum of **one** MAC address, the host's second MAC address would trigger a violation. On a port toward a virtualized host, you have to set the maximum based on the number of VMs.
- **Router ACLs** (L56): they look at IP addresses. The shop server keeps its `.170`, so `STOREROOM-IN` still works just as it is.

On the host side, the technician creates the two port groups, **VLAN 10** and **VLAN 99**, in the vSwitch and connects the right thing to each one. If the numbers on the two sides do not match, the VM cannot communicate: if the tag's VLAN is not allowed on the trunk, the switch drops the frames; if it is allowed but it is the wrong one (for example 99 instead of 10), the frames end up in the wrong VLAN. If a VM cannot communicate, this is one of the first things to check.

The check, from the switch:

```
SW1-OFFICE#show interfaces FastEthernet0/5 trunk

Port        Mode             Encapsulation  Status        Native vlan
Fa0/5       on               802.1q         trunking      999

Port        Vlans allowed on trunk
Fa0/5       10,99

Port        Vlans allowed and active in management domain
Fa0/5       10,99

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/5       10,99
```

```
SW1-OFFICE#show mac address-table interface FastEthernet0/5
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  10    5254.0012.a170    DYNAMIC     Fa0/5
  99    b8ca.3a5d.0e21    DYNAMIC     Fa0/5
Total Mac Addresses for this criterion: 2
```

Two MAC addresses behind a single port, in two different VLANs: the one of the shop server's vNIC (prefix `5254.00`, locally administered) and the one of the host's physical card, used by the management interface. Both MAC addresses are examples.

> **Common mistake.** Moving a server into a VM and looking only at the IP address. The **MAC address** changes too, and everything tied to the MAC address must be updated: ARP ACLs, port security, DHCP reservations. The alternative is to give the vNIC the old server's MAC address, if the hypervisor allows it; in that case the old server must **never** go back on the network, or the same MAC address would show up on two ports.

> **On the exam.** Objective 2.2.d asks you to configure ports toward **virtualized hosts**. Recognize the case by its signs: several VLANs behind a single port, several MAC addresses on the same port, no BPDUs from the other end. The answer is almost always a **trunk** with only the VLANs that are needed (and, if the host has two network cards, perhaps an **EtherChannel** to the switch, L32). If **everything** on the host, management interface included, were in **one** VLAN, an access port would be enough.

<a id="es-l60-01"></a>
**Worked example · ES-L60-01** · reading the signs of a virtualized host

On another switch, at another company, you find this table:

```
SWX#show mac address-table interface GigabitEthernet1/0/11
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  20    0050.5691.3c0a    DYNAMIC     Gi1/0/11
  20    0050.5691.77e2    DYNAMIC     Gi1/0/11
  30    0050.5691.0b14    DYNAMIC     Gi1/0/11
 100    a0b3.cc41.9d02    DYNAMIC     Gi1/0/11
Total Mac Addresses for this criterion: 4
```

**The reasoning:**

1. Four MAC addresses behind one port: there is more than one device behind it.
2. Three MAC addresses start with `0050.56`, the VMware prefix: they are vNICs of VMs.
3. There are three VLANs (20, 30, 100): the port **must** be a trunk, because an access port belongs to a single VLAN.
4. The MAC address in VLAN 100 has a different prefix: it is most likely the host's physical card, used for management (VLAN 100 is that company's management VLAN).

**Conclusion:** behind `Gi1/0/11` there is a virtualization host with at least three VMs, in two VLANs, plus its management interface. VLAN 20 has **two** VMs; the allowed list on the trunk must contain at least 20, 30, and 100.

> **Break.** If you need one, stop here. When you come back, answer: what does a vSwitch do? Why is the port toward `HV1` a trunk and not an access port?

---

<a id="l60_6"></a>
## 60.6 Containers

A VM is a whole computer: its operating system has a kernel, drivers, and system services, and it takes up several gigabytes of disk and memory before it even runs the program you need. Sometimes that is too much. If all you need is **one program**, with its libraries, you can package just that: this is a **container**.

The words to know:

- **Image**: the read-only package that contains the program, its libraries, and the basic configuration files. It is often tens or hundreds of megabytes, not gigabytes. It is built from a written recipe (for Docker, a file called `Dockerfile`).
- **Registry**: the “warehouse” you download images from, either public (like Docker Hub) or private.
- **Container**: a **running** image. You can start many identical containers from the same image.
- **Runtime** (*container runtime*, also called the container engine): the software that downloads the images, starts and stops the containers, and isolates them. Examples: **Docker**, **Podman**, **containerd**.

And now the key point. A container **does not have its own kernel**: it uses the **kernel of the host's operating system**, shared with all the other containers. The kernel shows it a private world, using three tools (on Linux):

- **an isolated view** (*namespaces*): the container sees only its own processes, its own file system, its own network interfaces, and its own hostname;
- **resource limits** (*cgroups*): it cannot use more processor or memory than it has been given;
- **a layered file system**: the image stays read-only; whatever the container writes goes into a layer of its own, which disappears with the container (data you want to keep goes in an external **volume**).

Here is the answer to **P-L60-02**: it is **D**, the host's **kernel**. Containers do not have one of their own (**A**): this is what makes them light and quick to start (seconds or less, compared with the tens of seconds, or minutes, of a VM that has to boot a whole operating system). There is no hypervisor in between (**B**): a container is a normal process on the host, but isolated. And the IP address (**C**) is not necessarily shared: with the most common setup, each container has its own private address behind a virtual bridge, as you will see in a moment.

One practical consequence of the shared kernel: a container made for Linux needs a **Linux** kernel. On Windows and macOS, Docker Desktop solves this behind the scenes: it starts a small **Linux VM** and runs the containers inside it.

**Containers on the network.** The runtime usually creates a virtual **bridge** in the host (with Docker it is called `docker0` and uses the network `172.17.0.0/16` by default), and each container gets a private address there. To reach the outside network, the host performs NAT with its own address; to reach a service inside the container from outside, you **publish a port**: with `-p 8080:80`, anyone who connects to TCP port 8080 on the host reaches port 80 of the container. It is the same idea as port forwarding on routers (L45).

<a id="f-l60-03"></a>
**Figure 60.3**

![Comparison of two stacks. Virtual machines: hardware, hypervisor, and three VMs, each with its own operating system, kernel included, libraries, and application. Containers: hardware, host operating system with a single kernel, container runtime, and three containers that hold only libraries and an application. VMs are heavier and slower to start; containers are lighter and faster.](../figure/L60/F-L60-03.svg)

VMs each bring their own operating system on top of a hypervisor; containers share the host's kernel and bring only the program and its libraries. Times and sizes are orders of magnitude (T-L60-02).

<a id="q-l60-04"></a>
**Stop and try · Q-L60-04** · *single choice*

The camera supplier offers its recording software as a **container for Linux**. Where can the garage run it?

- **A.** On any system, because the container brings its own kernel with it.
- **B.** Only on a Cisco switch.
- **C.** Only on a type 1 hypervisor.
- **D.** On a Linux host (or VM) with a container runtime.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** This is the most common misconception: the container does **not** bring a kernel, it uses the host's.
- **B.** Some Cisco switches can host containers (see the box “Containers inside network devices” in 60.6), but that is a special case, not the only option.
- **C.** A container does not need a hypervisor; what it needs is an operating system.
- **D.** Correct: it needs a Linux kernel and a runtime (Docker, Podman…). It can also be a Linux VM inside `HV1`: containers and VMs work very well together.

</details>

> **In the real world · Containers inside network devices.** Several Cisco switches and routers running IOS XE can host small applications in containers alongside the network operating system (*application hosting*): for example a monitoring agent or a diagnostic tool that runs right on the switch. The supported platforms and the limits change between models and versions: check them in the device documentation.

---

<a id="l60_7"></a>
## 60.7 VM or container?

They are not rivals: they answer different questions. A VM imitates **a computer**; a container packages **an application**.

<a id="t-l60-02"></a>
**Table 60.2 · T-L60-02** · VMs and containers compared

| | Virtual machine | Container |
| --- | --- | --- |
| What it virtualizes | the hardware: a complete computer | the operating system: a private view of the same kernel |
| What runs it | the hypervisor | the container runtime, on the host's operating system |
| Operating system | each has its own, kernel included | shared: the host's kernel |
| Different systems on the same host | yes (Windows and Linux together) | no: same type of kernel as the host |
| Typical size | gigabytes | megabytes (tens or hundreds) |
| Startup | tens of seconds or minutes | seconds or less |
| Isolation | strong: the hypervisor is the boundary | good, but weaker: the kernel is shared |
| Typical use | complete servers, different systems, programs not designed for containers | applications split into many small services (*microservices*), many identical copies, test environments to recreate quickly |

Two observations from a technician's point of view. First: for **isolation**, VMs are still stronger, because a flaw in the shared kernel can, in theory, affect all the containers on the host. Second: they are often used **together**, with the containers running inside VMs. In the cloud this is almost always the case.

When there are hundreds of containers, spread over many hosts, an **orchestrator** takes charge of them (the best known is **Kubernetes**): it decides where to start them, restarts them if they crash, and adds copies when the load grows. For the CCNA it is enough to know that it exists.

<a id="cg-l60-01"></a>
**Guided case · CG-L60-01** · VM or container for the garage

The technician asks you to choose for three requests. Fill in the blanks.

1. The shop software, which the supplier distributes as an installation for Windows Server. Choice: **____**, because **____**.
2. A small web server that has to show the status of repairs in the waiting room, prepared by a developer as an image. Choice: **____**, which can run in a Linux **____** already present on `HV1`.
3. A test environment for Ansible (L62), to be deleted and recreated exactly the same each time. Both choices work; a container is **____ to recreate**, a Linux VM is **closer to ____**.

<details>
<summary>Feedback</summary>

1. **VM**, because the shop software needs a whole operating system (and it has to be Windows: it cannot share a Linux kernel).
2. **Container**, which can run in a Linux **VM** already present on `HV1`, with a runtime installed.
3. A container is **faster** to recreate; a Linux VM is **closer to a real computer**, like the one you will work from. In this book you will use a Linux VM, which is also your lab.

</details>

---

<a id="l60_8"></a>
## 60.8 The cloud in brief

Virtualization is the foundation of the **cloud**. A cloud provider has data centers full of hosts and rents you a share of their resources over the Internet, and you pay for what you use. The most quoted definition (from NIST, the United States standards agency) stresses a few characteristics: resources are **on demand**, so you get them yourself from a portal; **accessible over the network**; **shared** among many customers; **elastic** (they grow and shrink quickly); and **measured** (you pay for what you use).

What do you rent? It depends on **where your work ends** and the provider's begins.

<a id="t-l60-03"></a>
**Table 60.3 · T-L60-03** · service models

| Model | The provider manages | You manage | Example for the garage |
| --- | --- | --- | --- |
| **IaaS** (*Infrastructure as a Service*) | data center, hosts, network, hypervisor | the VMs: operating system, updates, programs, data | moving the shop software VM to a VM rented in the cloud |
| **PaaS** (*Platform as a Service*) | everything up to the platform (operating system, database, runtime environment) | your application and its data | the developer's website uploaded to a platform that runs it |
| **SaaS** (*Software as a Service*) | everything, application included | only how you use it, the users, and the data | email at the provider; the backup service from L06 |

And **who** uses that infrastructure:

- **public cloud**: the provider's infrastructure, shared with many customers (each one isolated from the others);
- **private cloud**: an infrastructure with the same characteristics (portal, resources on demand) but **dedicated** to a single organization, in its own data center or at a provider;
- **hybrid cloud**: public and private (or on-premises) used together and connected, for example with a VPN (L59).

After this lesson, the garage is a small **hybrid** case in the broad sense: the shop software runs on site on `HV1`, while email, the website, and the backup are with outside providers. Note that a virtualization host with two VMs is **not** a private cloud. It lacks the self-service portal and the elasticity: it is simply **on-premises virtualization**.

> **On the exam.** Objective 1.2 of v2.0 names hypervisors, VMs, and containers, not the cloud. The distinctions in this section are the context in which those technologies live, and they may appear in questions on related topics, which the official exam topics allow for. You do not need more detail than this.

<a id="q-l60-05"></a>
**Stop and try · Q-L60-05** · *matching*

Match each service with its model.

| Service | Model |
| --- | --- |
| 1. A rented Linux VM, whose system and updates you take care of | a. SaaS |
| 2. The garage's email at the provider | b. PaaS |
| 3. A platform to which you hand over only the website's code, and which runs it for you | c. IaaS |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–b.** The more the provider takes care of, the higher you go from IaaS to SaaS.

</details>

---

<a id="l60_9"></a>
## 60.9 Lab

<a id="a-l60-01"></a>
**Activity · A-L60-01** · the trunk to the host in Packet Tracer

Packet Tracer has no hypervisor. But we can **simulate** the network side with an honest trick: a second 2960 switch plays the part of the **vSwitch** inside the host, and two servers play the VM and the management interface. What `SW1-OFFICE` sees is the same as with a real host: a trunk with two VLANs and two MAC addresses.

Suggested file: `L60_host_virtuale.pkt`. If you do not have it, build the topology:

| Device | Model in Packet Tracer | Connection | Addresses |
| --- | --- | --- | --- |
| `SW1-OFFICE` | 2960-24TT | `Fa0/5` ↔ `HV1-VSWITCH` `Gi0/1`; `Fa0/2` ↔ `PC-OFFICE` | SVI VLAN 99: `192.168.10.226/28` |
| `HV1-VSWITCH` | 2960-24TT (plays the vSwitch) | `Fa0/1` ↔ `VM-SHOPAPP`; `Fa0/2` ↔ `HV1-MGMT` | — |
| `VM-SHOPAPP` | Server-PT | `Fa0/1` of `HV1-VSWITCH` | `192.168.10.170/27`, gateway `.161` |
| `HV1-MGMT` | Server-PT | `Fa0/2` of `HV1-VSWITCH` | `192.168.10.233/28`, gateway `.225` |
| `PC-OFFICE` | PC-PT | `Fa0/2` of `SW1-OFFICE` | `192.168.10.175/27`, gateway `.161` |

1. On **both** switches create VLANs 10 (OFFICE), 99 (MGMT), and 999 (NATIVE). On `SW1-OFFICE` make `Fa0/2` an access port in VLAN 10 and create the SVI `interface vlan 99` with `192.168.10.226 255.255.255.240`.
2. On `SW1-OFFICE`, configure `Fa0/5` as in 60.5. Here there really is a switch at the other end, so **skip** `spanning-tree portfast trunk`: with a real host you would include it. The protections from L57 and L58 are not enabled here: you do not need the ARP ACL.
3. On `HV1-VSWITCH` configure the “host side”: `Gi0/1` as a trunk with native VLAN 999 and allowed VLANs 10 and 99; `Fa0/1` as an access port in VLAN 10 (this is the “VLAN 10 port group”); `Fa0/2` as an access port in VLAN 99.
4. Configure the addresses and gateways of the three end devices (*Desktop* tab → *IP Configuration*).
5. From `PC-OFFICE` run `ping 192.168.10.170`. From `SW1-OFFICE` run `ping 192.168.10.233`.
6. On `SW1-OFFICE`: `show interfaces trunk` and `show mac address-table`.

<details>
<summary>What to expect</summary>

Both pings succeed (the first may lose a packet because of ARP, L20). The two tests do not need the router: each one stays inside its own VLAN.

`show interfaces trunk`, on the `Fa0/5` line, shows `Mode on`, `802.1q`, `trunking`, native VLAN `999`, and `10,99` in the allowed and active VLANs. (The form in 60.5, with the port name before `trunk`, is for real devices.) The MAC address table shows **two** entries on `Fa0/5`: one in VLAN 10 (`VM-SHOPAPP`) and one in VLAN 99 (`HV1-MGMT`). In Packet Tracer the MAC addresses are generated by the program, so they do not have the `5254.00` prefix from 60.5. With the Packet Tracer model you may also see in the table the MAC address of `HV1-VSWITCH` itself, which sends its own BPDUs and other control messages: this is a limitation of the simulation, because a real vSwitch usually does not take part in spanning tree.

If the ping to `.170` fails, check the allowed VLANs on **both** sides and check that `Fa0/1` of `HV1-VSWITCH` is in VLAN 10: a mistake there is the equivalent of the wrong port group.

</details>

<a id="a-l60-02"></a>
**Activity · A-L60-02** · your Linux VM (and a container)

This is the VM you will use throughout Part IX. The instructions are general, because the menus change between versions.

1. Install a **type 2** hypervisor on your computer (for example VirtualBox) and create a VM with 2 vCPUs, 4 GB of memory, and 25 GB of disk. Install a Linux server distribution with long-term support on it (for example Ubuntu Server LTS or Debian), downloaded from the distribution's **official website**.
2. In the VM's network settings, leave the **NAT** mode. Start the VM and, inside it, type `ip a`. Write down the IPv4 address and the MAC address of the network card.
3. Shut down the VM, switch the network card to **bridged** mode (*Bridged Adapter*), start the VM again, and repeat `ip a`.
4. Optional, with the container: install the runtime (`sudo apt install podman` on Ubuntu or Debian), then compare the VM's kernel with the one a container sees:

```
user@labvm:~$ uname -r
user@labvm:~$ podman run --rm docker.io/library/alpine uname -r
```

<details>
<summary>What to expect</summary>

2. In NAT mode the VM gets a private address from a small DHCP server inside the hypervisor (with VirtualBox, usually `10.0.2.15/24`) and goes out to your network with your PC's address, as if it were behind a router performing NAT. With VirtualBox, the virtual card's MAC address usually starts with `08:00:27`.
3. In bridged mode the VM appears on your home network as one more device: it gets an address from **your** router, on the same network as the PC. If the PC is connected by **cable**, its physical card now carries frames with two different MAC addresses: it is the case from 60.4, on a small scale. If the PC is on **Wi-Fi**, this does not happen: a Wi-Fi card can usually transmit only with its own MAC address, and VirtualBox replaces the VM's address with the PC's. Some company networks do not accept bridged mode: in that case go back to NAT.
4. The two commands print **the same** kernel version number, even though the container is based on another distribution (Alpine): this proves that the container uses the host's kernel. The first start downloads the image (a few megabytes) from the registry; later ones start in an instant. With Docker instead of Podman the command is `sudo docker run --rm alpine uname -r` (without `sudo` it works only if your user is in the `docker` group).

</details>

<a id="ct-l60-01"></a>
**Your turn · CT-L60-01** · the second VM, without instructions

On `HV1` the technician creates a second VM, a Linux one, called `AUTOMATION`: it will be the place from which you manage the network devices in the next lessons. It is in VLAN 99 with the address `192.168.10.236/28`. Add it to the lab from A-L60-01 and get it to answer a ping from `SW1-OFFICE`. Before you start, decide: do you need to change anything on port `Fa0/5` of `SW1-OFFICE`? And on `HV1-VSWITCH`?

<details>
<summary>Solution</summary>

On port `Fa0/5` of `SW1-OFFICE` **you do not need to change anything**: VLAN 99 is already allowed on the trunk. On `HV1-VSWITCH` you only need to connect a new Server-PT (`AUTOMATION`) to a free port, for example `Fa0/3`, as an access port in **VLAN 99**: it is like connecting the new VM to the port group that already exists. Address `192.168.10.236`, mask `255.255.255.240`, gateway `192.168.10.225`. The ping from `SW1-OFFICE` to `192.168.10.236` succeeds, and `show mac address-table` now shows **three** entries on `Fa0/5`, two of them in VLAN 99, plus possibly one for `HV1-VSWITCH` itself (if one is missing, that device has been silent for more than 5 minutes: ping it and look again).

On the real network you do not need to touch the protections from 60.5 either: snooping and DAI are not enabled in VLAN 99, and `AUTOMATION` will be able to open SSH sessions to the network devices because the ACL `MGMT-VTY` permits the whole network `192.168.10.224/28` ([55.8 in L55](L55_acl_standard.md#l55_8)).

If the new VM had been in a new VLAN instead (for example 20), you would have had to create the VLAN on both switches and add it on **both** ends of the trunk with `switchport trunk allowed vlan add 20`.

</details>

---

<a id="l60_10"></a>
## 60.10 Explain it in your own words

<a id="e-l60-01"></a>
**Explain it in your own words · E-L60-01** · *open answer*

Prepare for Marta the answer to her question in 60.1, in 6–8 lines: what she is buying with the second quote, what she gains, and what new risk she is taking. Use the words host, virtual machine, and snapshot.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that the **host** is a physical server that runs several simulated computers, the **virtual machines**;
- mentions at least two concrete advantages (less hardware, **snapshots** before updates, moving the VM to a new host without reinstalling);
- states the risk: a failure of the host stops all the VMs, so you need real backups (a snapshot is not one).

**Example:** “With the second quote you are buying a bigger server, the host, which runs several virtual computers inside it. The first will be the shop software, identical to today, with the same address. When we need another server you will not have to buy one: we will create it inside the host in a few minutes. Before every update of the shop software we will take a snapshot, so if something goes wrong we can go back right away. And when the host gets old, we will move the virtual machines to a new one without reinstalling anything. The risk is that if the host breaks, all the machines stop together: that is why the host has redundant disks and we will keep making the backup every evening.”

</details>

---

<a id="l60_r2"></a>
## Summary

- **Virtualization** divides a physical server (the **host**) into several **virtual machines**. The **hypervisor** creates the VMs, divides the resources among them, and isolates them.
- A **VM** has vCPUs, memory, a **virtual disk** (files on the host), one or more **vNICs**, and a complete guest operating system.
- **Type 1** (*bare metal*): on the hardware; servers and data centers (ESXi, Hyper-V, KVM). **Type 2** (*hosted*): on top of an operating system; PCs and testing (VirtualBox, VMware Workstation).
- The vNICs connect to a **vSwitch** with a port group for each VLAN; the vSwitch leaves the host through an **uplink**. Traffic between VMs on the same host and in the same VLAN **does not leave** the host.
- The switch port toward a host with several VLANs is an **802.1Q trunk** with **only** the VLANs that are needed, a native VLAN with no hosts, `nonegotiate`, and PortFast for trunks. Signs of a virtualized host: several MAC addresses and several VLANs behind one port, prefixes such as `00:50:56` or `52:54:00`.
- When a server becomes a VM, its **MAC address** changes: update the DAI ARP ACL and port security, if you use them.
- A **container** is a running **image**, managed by a **runtime** (Docker, Podman); it is isolated (namespaces, cgroups) but **shares the kernel** of the host. Lighter and faster than a VM, weaker isolation, same type of kernel as the host.
- **Cloud:** IaaS (you rent VMs), PaaS (you rent the platform), SaaS (you use the program); public, private, hybrid.

---

<a id="l60_v"></a>
## 60.11 Lesson quiz

Twelve questions; the last four review L28, L12, L11, and L45. Write down how sure you are, then check your answers in section 60.12.

<a id="v-l60-01"></a>
### V-L60-01 · single choice

Which sentence describes a type 1 hypervisor?

- **A.** A program you install on top of Windows or macOS to create VMs.
- **B.** Software that is installed directly on the server's hardware and runs the VMs.
- **C.** The runtime that starts containers.
- **D.** A VM with special privileges that manages the others.

<a id="v-l60-02"></a>
### V-L60-02 · multiple choice (more than one correct answer)

Which resources does a virtual machine have? Select all the correct answers.

- **A.** A virtual processor (vCPU).
- **B.** One or more virtual disks.
- **C.** One or more virtual network cards (vNICs), with a MAC address.
- **D.** Its own physical connection to the switch, always required.
- **E.** Its own operating system, with its own kernel.

<a id="v-l60-03"></a>
### V-L60-03 · true or false, with reasons

“Two VMs on the same host and in the same VLAN communicate through the physical switch the host is connected to.”

<a id="v-l60-04"></a>
### V-L60-04 · find the mistake

A virtualization host has VMs in VLANs 10 and 20 and its management interface in VLAN 99. The VMs in VLAN 20 cannot communicate with the rest of the network; the others can. Here is the switch port:

```
interface GigabitEthernet1/0/8
 description HOST-VIRT trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,99
 switchport mode trunk
 switchport nonegotiate
```

What is the mistake, and how do you fix it?

<a id="v-l60-05"></a>
### V-L60-05 · single choice

A container is started on a Linux host with kernel 6.8, from an image of a different Linux distribution. Which kernel does it use?

- **A.** The host's 6.8 kernel.
- **B.** The kernel included in the image.
- **C.** A kernel supplied by the hypervisor.
- **D.** No kernel: containers do not need one.

<a id="v-l60-06"></a>
### V-L60-06 · matching

Match each term with its definition.

| Term | Definition |
| --- | --- |
| 1. Image | a. The software that downloads, starts, and isolates containers |
| 2. Registry | b. A running image |
| 3. Runtime | c. The read-only package with the program and its libraries |
| 4. Container | d. The warehouse images are downloaded from |

<a id="v-l60-07"></a>
### V-L60-07 · scenario

On a single physical server, a company wants to run three Linux services and an application that exists only for Windows Server. Choose between VM and container for each one, and give your reasons in two lines.

<a id="v-l60-08"></a>
### V-L60-08 · single choice

A company rents some VMs from a provider and installs and updates the operating system and programs on them itself. Which service model is it using?

- **A.** SaaS
- **B.** PaaS
- **C.** IaaS
- **D.** Private cloud

<a id="v-l60-09"></a>
### V-L60-09 · review L28 · single choice

On the trunk to `HV1` the native VLAN is 999. By mistake, the technician configures the port group of the shop software VM in the vSwitch with “no VLAN” (untagged frames). Which VLAN does `SW1-OFFICE` associate the VM's frames with?

- **A.** VLAN 10, because the VM has an address from VLAN 10.
- **B.** None, because a trunk does not accept untagged frames.
- **C.** VLAN 1, because it is the default VLAN.
- **D.** VLAN 999, because it is the native VLAN of the trunk.

<a id="v-l60-10"></a>
### V-L60-10 · review L12 · scenario

At night the technician moves a VM, without shutting it down, from a host connected to `Gi1/0/11` to another host connected to `Gi1/0/12` of the same switch (*live migration*). The vNIC's MAC address does not change. What must happen in the switch's MAC address table, and what causes it?

<a id="v-l60-11"></a>
### V-L60-11 · review L11 · single choice

The MAC address `52:54:00:12:a1:70` belongs to a vNIC: what does its first byte tell you?

- **A.** It is a multicast address.
- **B.** It is a universal address, assigned to a manufacturer by the IEEE.
- **C.** It is a locally administered unicast address.
- **D.** It is the broadcast address.

<a id="v-l60-12"></a>
### V-L60-12 · review L45 · single choice

A container with a web server on port 80 is started with `-p 8080:80` on a host `192.168.10.236`. Which address must the browser of a PC on the network use to reach it?

- **A.** `http://192.168.10.236:80`
- **B.** `http://192.168.10.236:8080`
- **C.** `http://172.17.0.2:8080`
- **D.** `http://192.168.10.236`, with no port

---

<a id="l60_s"></a>
## 60.12 Explained solutions

<a id="s-v-l60-01"></a>
### Solution V-L60-01

**Correct answer: B.**

- **A.** That is type 2: on top of an operating system.
- **B.** Correct: *bare metal*, directly on the hardware.
- **C.** The runtime manages containers, not VMs, and it is not a hypervisor.
- **D.** Some hypervisors have a privileged service VM, but that is not the definition of type 1.

Reread [60.3](#l60_3).

<a id="s-v-l60-02"></a>
### Solution V-L60-02

**Correct answers: A, B, C, E.**

- **A.** Correct.
- **B.** Correct: files or volumes on the host.
- **C.** Correct: the hypervisor assigns the MAC address.
- **D.** VMs connect to the vSwitch; the physical cable belongs to the host and is shared.
- **E.** Correct: this is the main difference from containers.

Reread [60.2](#l60_2).

<a id="s-v-l60-03"></a>
### Solution V-L60-03

**False.** Same VLAN and same host: the **vSwitch** delivers the frames directly, without sending them out of the uplink. The physical switch does not see that traffic. Reread [60.4](#l60_4).

<a id="s-v-l60-04"></a>
### Solution V-L60-04

VLAN **20** is missing from the allowed list: the trunk carries only 10 and 99, and frames tagged 20 are dropped. The fix, in interface configuration mode: `switchport trunk allowed vlan add 20` (or `switchport trunk allowed vlan 10,20,99`). Be careful not to type `switchport trunk allowed vlan 20` on its own: it would **replace** the list and cut off VLANs 10 and 99. Reread [60.5](#l60_5).

<a id="s-v-l60-05"></a>
### Solution V-L60-05

**Correct answer: A.**

- **A.** Correct: the kernel is shared with the host.
- **B.** The image contains programs and libraries, not a kernel that gets booted.
- **C.** Containers do not involve a hypervisor.
- **D.** Every process needs a kernel: the container uses the host's.

Reread [60.6](#l60_6).

<a id="s-v-l60-06"></a>
### Solution V-L60-06

**1–c, 2–d, 3–a, 4–b.** Reread [60.6](#l60_6).

<a id="s-v-l60-07"></a>
### Solution V-L60-07

The Windows application goes in a **VM**: it needs its own operating system, and a container on a Linux host would share a Linux kernel. The three Linux services can go in **containers** (light, quick to update), for example inside a Linux VM on the same host, or in three VMs if you need stronger isolation. An answer that puts everything in VMs is not wrong, but it wastes resources. Reread [60.7](#l60_7).

<a id="s-v-l60-08"></a>
### Solution V-L60-08

**Correct answer: C.**

- **A.** With SaaS you do not install anything: you use a ready-made program.
- **B.** With PaaS the provider takes care of the operating system.
- **C.** Correct: you rent the infrastructure (VMs) and take care of everything else.
- **D.** “Private” tells you **who** the infrastructure is for, not what you rent: it is a deployment model, not a service model.

Reread [60.8](#l60_8).

<a id="s-v-l60-09"></a>
### Solution V-L60-09

**Correct answer: D.**

- **A.** The switch does not look at the IP address to decide the VLAN: an untagged frame on a trunk belongs to the **native VLAN**.
- **B.** 802.1Q allows untagged frames: they belong to the native VLAN.
- **C.** VLAN 1 is the **default** native VLAN, but here it has been changed to 999.
- **D.** Correct: to the switch they are frames in VLAN 999, which on this trunk is not even one of the allowed VLANs: they reach no one, and the shop software disappears. This is one of the reasons why the tag in the port group must match the switch.

Reread [28.4 in L28](L28_trunk.md#l28_4).

<a id="s-v-l60-10"></a>
### Solution V-L60-10

The entry for the VM's MAC address must move from `Gi1/0/11` to `Gi1/0/12`. The switch updates it as soon as it receives a frame **with that source MAC address** on `Gi1/0/12` (learning from the source MAC address, L12). To avoid waiting for the first frame the VM happens to send, the destination hypervisor usually sends an announcement frame right away on the VM's behalf (for example a gratuitous ARP or a similar frame, L20). Reread [12.2 in L12](L12_switch.md#l12_2).

<a id="s-v-l60-11"></a>
### Solution V-L60-11

**Correct answer: C.**

- **A.** The multicast bit (I/G) is the least significant bit of `0x52` = `0101 0010`: it is 0, so the address is unicast.
- **B.** The second bit from the right (U/L) is 1: the address is not universal.
- **C.** Correct: locally administered, unicast.
- **D.** The broadcast address is `ff:ff:ff:ff:ff:ff`.

Reread [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).

<a id="s-v-l60-12"></a>
### Solution V-L60-12

**Correct answer: B.**

- **A.** Port 80 is the container's **internal** port; the port published on the host is 8080.
- **B.** Correct: the host's address and the published port, 8080; the host translates it to port 80 of the container, like port forwarding.
- **C.** `172.17.0.2` would be the container's private address, behind the host's bridge: other PCs cannot reach it, and the internal port is not 8080.
- **D.** With no port, the browser uses port 80 of the host, where there is nothing.

Reread [60.6](#l60_6) and [45.7 in L45](L45_nat.md#l45_7).

---

<a id="l60_k"></a>
## 60.13 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L60-01 | What does a hypervisor do? | Creates the VMs, divides the host's resources among them, and isolates them |
| K-L60-02 | Type 1 and type 2? | Type 1 on the hardware (ESXi, Hyper-V, KVM); type 2 on top of an operating system (VirtualBox, VMware Workstation) |
| K-L60-03 | What is a vSwitch? | A software switch in the hypervisor that connects the VMs' vNICs to one another and to the physical uplink |
| K-L60-04 | Switch port toward a host with VMs in several VLANs? | 802.1Q trunk with only the VLANs that are needed, native VLAN with no hosts, nonegotiate, PortFast for trunks |
| K-L60-05 | What do the containers on a host share? | The kernel of the host's operating system |
| K-L60-06 | Image, registry, runtime, container? | Read-only package; warehouse of images; engine that runs them; running image |
| K-L60-07 | VM or container: which isolates more? | The VM (the hypervisor is the boundary); the container shares the kernel |
| K-L60-08 | IaaS, PaaS, SaaS? | You rent VMs and take care of the system; you rent the platform and take care of the application; you use a ready-made program |
| K-L60-09 | Typical MAC prefixes of VMs? | VMware `00:50:56`; KVM `52:54:00`; VirtualBox `08:00:27` |
| K-L60-10 | Is a snapshot a backup? | No: it is on the same host; it is for going back after a change |

---

<a id="l60_f"></a>
## Lesson sources

- Cisco, official exam topics for 200-301 v2.0: objectives 1.2 and 2.2.d.
- P. Mell, T. Grance, *The NIST Definition of Cloud Computing*, NIST SP 800-145, 2011 (characteristics, service models, and deployment models).
- G. J. Popek, R. P. Goldberg, “Formal Requirements for Virtualizable Third Generation Architectures”, *Communications of the ACM* 17(7), 1974 (definition of a hypervisor).
- NIST, [*Guide to Security for Full Virtualization Technologies*](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-125.pdf), SP 800-125, 2011 (what the hypervisor isolates, and what it does not).
- IEEE Std 802.1Q-2022 (VLAN tag).
- Open Container Initiative, *Image Format Specification* and *Runtime Specification* (images and runtime) (versions 1.1.1 and 1.3.0).
- Linux man-pages, `namespaces(7)` and `cgroups(7)`.
- Docker documentation (`bridge` network, publishing ports) and Podman documentation. Using `docker` without `sudo`: Docker Docs, [*Linux post-installation steps for Docker Engine*](https://docs.docker.com/engine/install/linux-postinstall/).
- Documentation for Oracle VirtualBox (NAT and bridged network modes), VMware (MAC prefix `00:50:56`), and QEMU/KVM (prefix `52:54:00`).
- Broadcom, *vSphere Networking*, “MAC Address Generation on ESXi Hosts”, vSphere 8.0 (prefix `00:0C:29`): <https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vsphere-networking/mac-addresses/mac-address-generation-on-esxi-hosts.html>.
- Oracle VirtualBox, source code, `HostImpl.cpp` (prefix `08:00:27` in the open source version): <https://raw.githubusercontent.com/VirtualBox/virtualbox/main/src/VBox/Main/src-server/HostImpl.cpp>.
- Cisco, *VLAN Configuration Guide* (trunks) and *Layer 2 Configuration Guide* (`spanning-tree portfast trunk`), Catalyst 9300, IOS XE 17.12; *Programmability Configuration Guide*, IOS XE 17.12, chapter “Application Hosting” (the form of the PortFast command for trunks varies between versions).

The host's name (`HV1`), its management address, port 5 of `SW1-OFFICE`, and the MAC addresses in the outputs are examples. Hypervisor products and license terms change often: this lesson deliberately avoids versions and prices.

---

[← Lesson 59 · VPNs and IPsec](L59_vpn_ipsec.md) · [Contents](../README.md#contents) · [Lesson 61 · Ways of managing a network →](L61_gestione_rete.md)
