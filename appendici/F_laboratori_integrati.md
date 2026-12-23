<a id="f"></a>

# Appendix F · Integrated labs

In the lessons, each lab trains one topic. A real network needs all of them at once: a PC that “doesn't work” may have the wrong VLAN, the wrong pool, or the wrong ACL, and it is up to you to work out which. These eight labs combine several lessons, with less and less help from the first to the last.

The cases are **fictional** and independent of each other and of Rossi's Garage. You can do them in any order, as long as you have finished the lessons listed; the suggested order is also the order of difficulty.

<a id="t-f00-01"></a>
**Table F.1 · T-F00-01** · the eight labs

| Lab | Topics | Lessons to finish first | Difficulty | Time | Help |
| --- | --- | --- | --- | --- | --- |
| [F.1 Quinterno Bookstore](#f_1) | switches, VLANs, trunk, SSH | L24–L28 | ●○○○○ | 1 h | every step, with the commands |
| [F.2 Tre Fontane Hostel](#f_2) | inter-VLAN routing, DHCP with a relay | L27–L28, L34–L37, L43 | ●●○○○ | 1 h 15 min | commands with blanks to fill in |
| [F.3 Radio Controvento](#f_3) | Rapid PVST+, EtherChannel, edge ports | L27–L32 | ●●○○○ | 1 h 15 min | command names, without the values |
| [F.4 Monte Rovere Honey Farm](#f_4) | static, default, and floating routes, IPv4 and IPv6 | L35, L37–L38 | ●●●○○ | 1 h 30 min | a table to fill in |
| [F.5 Valcupa Consortium](#f_5) | OSPF: cost, DR, advertised default | L37, L39–L40 | ●●●○○ | 1 h 30 min | separate hints, to read if you need them |
| [F.6 Pervinca Gallery](#f_6) | NAT, PAT, standard and extended ACLs | L25, L36, L45, L55–L56 | ●●●●○ | 1 h 45 min | just one tip on method |
| [F.7 Contrappunto Music School](#f_7) | eight faults in a network that is already configured | L26–L45, L55–L56, L65 | ●●●●○ | 2 h | only the users' reports |
| [F.8 Punta Grecale Aquarium](#f_8) | final test, from the addressing plan to acceptance testing | L17, L24–L45, L55–L58, L67 | ●●●●● | 3–4 h | none |

The times are estimates for someone doing the lab for the first time, including building the topology. If you need twice as long, that is fine.

## Before you start

**How to work.** Read the tasks, draw the network on paper, then build it. As you build it, give the PCs, servers, and printers the fixed addresses from the table: the tasks are mostly about routers and switches. After each block of commands, check your work: if you configure everything and test only at the end, you will be looking for your mistakes in one big pile. Go to the solution only after you have written down your own hypothesis. A solution that differs from the one in the book is right if it meets the requirements and passes all the checks.

**The devices.** **ISR4331** routers and **2960-24TT** switches in Packet Tracer. If you prefer a 3650, the port names change (`GigabitEthernet1/0/1` and so on), but the commands do not; you also have to give the 3650 its power supply module, in the *Physical* tab. In F.3, use the 2960s anyway: the STP costs in the text apply to their 100 Mbit/s ports.

**Port G0/0/2 on the ISR4331**, in our labs, is an empty SFP slot. Where the table of links uses it, first install a **GLC-T** module with the router turned off, as in [A-L35-02](../lezioni/L35_primo_router.md#a-l35-02). If the port does not appear right away, save the file, close it, and reopen it. If the port is there but the link to a PC's network card stays down, put a 2960 switch with its factory configuration in between (router on Gi0/1, PC on Fa0/1): the addresses and commands do not change.

**The cables.** Copper straight-through between different kinds of device (PC–switch, switch–router), crossover between devices of the same kind and between a PC and a router. Packet Tracer's automatic cable picks the right type, but sometimes not the right port: check it.

**How to read the configurations.** They are written as in `show running-config`: no prompts, with `!` separating the blocks. To use them, enter `configure terminal` and paste them in (*CLI* tab, *Paste* button), one block at a time. The passwords are **examples**: in a real network, you choose different ones. Switch interfaces are already turned on, but router interfaces are not: that is why you find `no shutdown` on the routers.

**What may not work in the simulator.** The configurations and outputs are written for IOS and IOS XE. We checked them against the documentation and with a simulation, that is, a program that reads the configurations and follows the packets. **No lab has been run yet** in Packet Tracer or on real devices. Each lab points out where the simulator may behave differently. In general: outputs may have fewer fields, `show running-config` does not always accept `| section`, and which router becomes `DR` or `BDR` also depends on which one starts up first.

---

<a id="f_1"></a>

## F.1 Quinterno Bookstore: two switches, three VLANs, and a locked door

*Guided · ●○○○○ · about 1 hour · lessons L24–L28 · suggested file: `F1_quinterno.pkt`*

**Goal.** Give two switches, fresh out of the box, a tidy configuration: names, VLANs, access ports, a trunk with a dedicated native VLAN, unused ports shut down, and management over SSH only.

**Scenario.** Quinterno Bookstore has the store at the front and, at the back, the office that handles orders. There is also a reading corner with two PCs for customers, one at the front and one at the back. The owner asks for two things: the customers' PCs must not talk to the store's PCs, and no outsider must be able to get into the switches. The router will come later: for now, the VLANs stay separate.

<a id="t-f01-01"></a>
**Table F.2 · T-F01-01** · links

| From | Port | To | Port |
| --- | --- | --- | --- |
| SW-COUNTER | Gi0/1 | SW-BACK | Gi0/1 |
| PC-TILL | Fa0 | SW-COUNTER | Fa0/1 |
| PC-READING1 | Fa0 | SW-COUNTER | Fa0/11 |
| PC-ORDERS | Fa0 | SW-BACK | Fa0/1 |
| PC-READING2 | Fa0 | SW-BACK | Fa0/11 |
| PC-TECH | Fa0 | SW-BACK | Fa0/22 |

<a id="f-f01-01"></a>
**Figure F.1**

![Two switches connected by a trunk. On the left, PC-TILL in VLAN 110 and PC-READING1 in VLAN 120; on the right, PC-ORDERS in VLAN 110, PC-READING2 in VLAN 120, and PC-TECH in VLAN 190.](../figure/F/F-F01-01.svg)

Quinterno Bookstore: two switches, one trunk, and three VLANs.

<a id="t-f01-02"></a>
**Table F.3 · T-F01-02** · addresses

| Device | Interface | VLAN | Address | Gateway |
| --- | --- | --- | --- | --- |
| PC-TILL | Fa0 | 110 STORE | `172.22.110.11/24` | — |
| PC-ORDERS | Fa0 | 110 STORE | `172.22.110.12/24` | — |
| PC-READING1 | Fa0 | 120 READING | `172.22.120.11/24` | — |
| PC-READING2 | Fa0 | 120 READING | `172.22.120.12/24` | — |
| PC-TECH | Fa0 | 190 MGMT | `172.22.190.10/28` | — |
| SW-COUNTER | Vlan190 | 190 MGMT | `172.22.190.2/28` | — |
| SW-BACK | Vlan190 | 190 MGMT | `172.22.190.3/28` | — |

On both switches: Fa0/1–10 in VLAN 110, Fa0/11–20 in VLAN 120, Fa0/22 in VLAN 190, and the rest parked in VLAN 901 and shut down.

### Tasks

For each step you get the commands for SW-COUNTER. On **SW-BACK**, you write them yourself, changing what needs to change: the name, the trunk description, and the management address.

1. **Topology.** Place the devices, run the cables from Table F.2, and give the PCs their addresses (*Desktop → IP Configuration*).
2. **Name and access.** From the console:

   ```
   enable
   configure terminal
   hostname SW-COUNTER
   no ip domain-lookup
   enable secret Example-Enable-1
   username tech privilege 15 secret Example-Tech-1
   line console 0
   login local
   logging synchronous
   exit
   ```

3. **VLANs.** Create them **before** you use them:

   ```
   vlan 110
   name STORE
   vlan 120
   name READING
   vlan 190
   name MGMT
   vlan 900
   name NATIVE
   vlan 901
   name PARKING
   exit
   ```

4. **Access ports.** One block for each job:

   ```
   interface range FastEthernet0/1 - 10
   switchport mode access
   switchport access vlan 110
   interface range FastEthernet0/11 - 20
   switchport mode access
   switchport access vlan 120
   interface FastEthernet0/22
   switchport mode access
   switchport access vlan 190
   exit
   ```

   *Stop and try:* can PC-TILL and PC-ORDERS reach each other yet? Make a prediction, then try it: the answer is at the end of the solution.

5. **Trunk.** On Gi0/1, with the dedicated native VLAN and the list of allowed VLANs:

   ```
   interface GigabitEthernet0/1
   description TRUNK to SW-BACK Gi0/1
   switchport mode trunk
   switchport trunk native vlan 900
   switchport trunk allowed vlan 110,120,190,900
   switchport nonegotiate
   exit
   ```

   SW-BACK is not configured yet: until step 8, the console may report `NATIVE_VLAN_MISMATCH`. This is normal; after step 8, the messages should stop.

6. **Unused ports.**

   ```
   interface range FastEthernet0/21, FastEthernet0/23 - 24, GigabitEthernet0/2
   switchport mode access
   switchport access vlan 901
   shutdown
   exit
   ```

7. **Management address and SSH.**

   ```
   interface Vlan190
   ip address 172.22.190.2 255.255.255.240
   no shutdown
   exit
   ip domain-name quinterno.example
   crypto key generate rsa
   ```

   When it asks for the modulus size, answer `2048`. Then:

   ```
   ip ssh version 2
   line vty 0 15
   login local
   transport input ssh
   exec-timeout 5 0
   end
   copy running-config startup-config
   ```

8. **SW-BACK.** Repeat steps 2–7 with the name `SW-BACK`, the description `TRUNK to SW-COUNTER Gi0/1`, and the address `172.22.190.3`.

### Checks

**1. The VLANs.** On SW-COUNTER (and exactly the same on SW-BACK):

```
SW-COUNTER# show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
110  STORE                            active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10
120  READING                          active    Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20
190  MGMT                             active    Fa0/22
900  NATIVE                           active
901  PARKING                          active    Fa0/21, Fa0/23, Fa0/24, Gi0/2
…
```

`Gi0/1` is not listed: it is an active trunk, and trunks do not belong to a single VLAN.

**2. The trunk.**

```
SW-COUNTER# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      900

Port        Vlans allowed on trunk
Gi0/1       110,120,190,900

Port        Vlans allowed and active in management domain
Gi0/1       110,120,190,900

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/1       110,120,190,900
```

**3. Who can talk to whom.**

| Test | Expected result | Why |
| --- | --- | --- |
| PC-TILL → `172.22.110.12` | replies | same VLAN, across the trunk |
| PC-READING1 → `172.22.120.12` | replies | same VLAN, across the trunk |
| PC-TILL → `172.22.120.11` | no reply | a different network, and there is no gateway |
| PC-TECH → `172.22.190.2` and `172.22.190.3` | both reply | management VLAN |

On its own, the third test does not prove that the VLANs keep the PCs apart: those PCs also have addresses on different networks. To be sure, give PC-READING1 the address `172.22.110.50/24` for a minute and repeat the ping from PC-TILL, this time to `.50`: now the IP network is the same and both cables go to the same switch, yet **there is still no reply**. What separates them is the VLAN. Then change the address back to `172.22.120.11`.

**4. SSH yes, Telnet no.** From PC-TECH, *Command Prompt*:

```
C:\> ssh -l tech 172.22.190.2
Password:
SW-COUNTER#
```

`telnet 172.22.190.2` should be refused. You land directly at the `#` prompt because the user has level 15. Repeat both tests with `172.22.190.3`.

**5. Ports shut down and configuration saved.** `show ip interface brief` shows `administratively down` for Fa0/21, Fa0/23, Fa0/24, and Gi0/2. `show startup-config` shows the name and the VLANs of the ports you configured.

<details>
<summary>Complete solution</summary>

```
hostname SW-COUNTER
!
no ip domain-lookup
enable secret Example-Enable-1
username tech privilege 15 secret Example-Tech-1
ip domain-name quinterno.example
!
vlan 110
 name STORE
vlan 120
 name READING
vlan 190
 name MGMT
vlan 900
 name NATIVE
vlan 901
 name PARKING
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 110
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 120
!
interface FastEthernet0/22
 switchport mode access
 switchport access vlan 190
!
interface range FastEthernet0/21, FastEthernet0/23 - 24, GigabitEthernet0/2
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface GigabitEthernet0/1
 description TRUNK to SW-BACK Gi0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 110,120,190,900
 switchport mode trunk
 switchport nonegotiate
!
interface Vlan190
 ip address 172.22.190.2 255.255.255.240
 no shutdown
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line console 0
 login local
 logging synchronous
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
```

```
hostname SW-BACK
!
no ip domain-lookup
enable secret Example-Enable-1
username tech privilege 15 secret Example-Tech-1
ip domain-name quinterno.example
!
vlan 110
 name STORE
vlan 120
 name READING
vlan 190
 name MGMT
vlan 900
 name NATIVE
vlan 901
 name PARKING
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 110
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 120
!
interface FastEthernet0/22
 switchport mode access
 switchport access vlan 190
!
interface range FastEthernet0/21, FastEthernet0/23 - 24, GigabitEthernet0/2
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface GigabitEthernet0/1
 description TRUNK to SW-COUNTER Gi0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 110,120,190,900
 switchport mode trunk
 switchport nonegotiate
!
interface Vlan190
 ip address 172.22.190.3 255.255.255.240
 no shutdown
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line console 0
 login local
 logging synchronous
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
```

**Answer to step 4.** No, for two reasons. SW-BACK is still empty: PC-TILL is in VLAN 110, PC-ORDERS in VLAN 1. And even with step 4 already done on SW-BACK, it would not be enough: Gi0/1 is still in VLAN 1, and the cable between the switches does not carry VLAN 110. (In that second case, if the two ports negotiated a trunk by themselves, the ping would succeed: so that nothing depends on negotiation, you type `switchport mode trunk` and turn negotiation off.)

The form `crypto key generate rsa general-keys modulus 2048` does in one line what step 7 does with the question about the modulus. If your version does not accept it, use the one in step 7.

</details>

### Common mistakes

| Symptom | Likely cause | Reread |
| --- | --- | --- |
| PCs in the same VLAN cannot reach each other across the two switches | the VLAN is missing on one switch, or from the allowed list | [28.7](../lezioni/L28_trunk.md#l28_7) |
| `NATIVE_VLAN_MISMATCH` messages on the console | native VLAN 900 on one side only | [28.4](../lezioni/L28_trunk.md#l28_4) |
| `crypto key generate rsa` rejected | the hostname or the domain name is missing | [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6) |
| `Vlan190` stays `up/down` | no active port in VLAN 190: the trunk is down or does not allow it | [25.5](../lezioni/L25_configurazione_base_ssh.md#l25_5) |
| After a restart, everything is gone | configuration not saved | [24.6](../lezioni/L24_ios.md#l24_6) |

---

<a id="f_2"></a>

## F.2 Tre Fontane Hostel: the VLANs talk to each other, and a remote server hands out the addresses

*Partly guided · ●●○○○ · about 1 hour and 15 minutes · lessons L27–L28, L34–L37, L43 · suggested file: `F2_ostello.pkt`*

**Goal.** Use router-on-a-stick to let three VLANs communicate, and use a relay to hand out addresses from a DHCP server on another network.

**Scenario.** Tre Fontane Hostel has network jacks in the rooms, a reception desk, and a small equipment room. The old router no longer has an Internet line to serve, but it still works: with the name `R-SERVICES`, it will be the DHCP server for the whole hostel. The new router, `R-HOSTEL`, connects the networks. The reception printer has a fixed address, because the hostel's booking software always looks for it there.

<a id="t-f02-01"></a>
**Table F.4 · T-F02-01** · links

| From | Port | To | Port |
| --- | --- | --- | --- |
| R-HOSTEL | G0/0/1 | SW-HOSTEL | Gi0/1 |
| SW-HOSTEL | Gi0/2 | SW-FLOOR | Gi0/1 |
| R-SERVICES | G0/0/0 | SW-HOSTEL | Fa0/21 |
| PC-ROOM1 | Fa0 | SW-HOSTEL | Fa0/1 |
| PC-RECEPTION | Fa0 | SW-HOSTEL | Fa0/11 |
| PRINTER | Fa0 | SW-HOSTEL | Fa0/12 |
| PC-ROOM2 | Fa0 | SW-FLOOR | Fa0/1 |

<a id="f-f02-01"></a>
**Figure F.2**

![R-HOSTEL at the top, connected to the switch SW-HOSTEL, which also connects SW-FLOOR, a PC in the rooms, the reception PC with the printer, and R-SERVICES. The DHCP request from a room goes up to R-HOSTEL as a broadcast and leaves it as a unicast to R-SERVICES.](../figure/F/F-F02-01.svg)

The Discover from a room reaches R-SERVICES only because R-HOSTEL turns it into a unicast message.

<a id="t-f02-02"></a>
**Table F.5 · T-F02-02** · addresses

| Device | Interface | VLAN | Address | Gateway |
| --- | --- | --- | --- | --- |
| R-HOSTEL | G0/0/1.210 | 210 ROOMS | `10.64.10.1/25` | — |
| R-HOSTEL | G0/0/1.220 | 220 RECEPTION | `10.64.10.129/26` | — |
| R-HOSTEL | G0/0/1.230 | 230 SERVICES | `10.64.10.193/28` | — |
| R-HOSTEL | G0/0/1.290 | 290 MGMT | `10.64.10.209/28` | — |
| R-SERVICES | G0/0/0 | 230 SERVICES | `10.64.10.194/28` | `10.64.10.193` |
| PRINTER | Fa0 | 220 RECEPTION | `10.64.10.135/26` | `10.64.10.129` |
| SW-HOSTEL | Vlan290 | 290 MGMT | `10.64.10.210/28` | `10.64.10.209` |
| SW-FLOOR | Vlan290 | 290 MGMT | `10.64.10.211/28` | `10.64.10.209` |
| PC-ROOM1 | Fa0 | 210 ROOMS | DHCP | DHCP |
| PC-ROOM2 | Fa0 | 210 ROOMS | DHCP | DHCP |
| PC-RECEPTION | Fa0 | 220 RECEPTION | DHCP | DHCP |

### Tasks

1. **The switches, on your own.** On both, create VLANs 210, 220, 230, 290, and 900 (native). Access ports on SW-HOSTEL: Fa0/1–10 in VLAN 210, Fa0/11–20 in VLAN 220, Fa0/21 in VLAN 230. On SW-FLOOR: Fa0/1–20 in VLAN 210. The trunks, all with native VLAN 900: Gi0/1 on SW-HOSTEL (210, 220, 230, 290, 900); Gi0/2 on SW-HOSTEL and Gi0/1 on SW-FLOOR (only 210, 290, 900). Then the management SVIs, with their gateway.

2. **The router, to complete.** On R-HOSTEL:

   ```
   interface GigabitEthernet0/0/1
    no shutdown
   interface GigabitEthernet0/0/1.210
    encapsulation dot1Q ____
    ip address 10.64.10.1 ________________
   interface GigabitEthernet0/0/1.220
    encapsulation ______________
    ip address 10.64.10.129 ________________
   interface GigabitEthernet0/0/1.230
    ________________________
    ip address 10.64.10.193 ________________
   ```

   Write the whole `.290` block yourself. *Stop and try:* from R-HOSTEL, `ping 10.64.10.210` and `ping 10.64.10.211`.

3. **The server, to complete.** On R-SERVICES: the address, then

   ```
   ip route 0.0.0.0 0.0.0.0 ____________
   ip dhcp excluded-address 10.64.10.1 10.64.10.9
   ip dhcp excluded-address ____________ ____________
   ip dhcp pool ROOMS
    network 10.64.10.0 ________________
    default-router ____________
   ip dhcp pool RECEPTION
    network ____________ ________________
    default-router ____________
   ```

   On the reception network, keep the first 11 addresses out of the pool, gateway included: they are for the printer and a few other devices with fixed addresses. Before you go on, calculate how many addresses each pool can lease.

4. **The relay, on your own.** Which subinterfaces of R-HOSTEL does it go on, and with which address?

5. **The clients.** Set the three PCs to DHCP and give the printer its fixed address.

6. **A question.** What is the default route on R-SERVICES for, if the server has only one cable and only one network? Answer, then remove it and request an address from a room. Then put it back.

### Checks

**1. The leased addresses.** On R-SERVICES (your MAC addresses and times will be different):

```
R-SERVICES# show ip dhcp binding
…
IP address      Client-ID/              Lease expiration    Type       State      Interface
…
10.64.10.10     0100.d0ba.1177.01       …                   Automatic  Active     GigabitEthernet0/0/0
10.64.10.11     0100.d0ba.1177.02       …                   Automatic  Active     GigabitEthernet0/0/0
10.64.10.140    0100.d0ba.1177.03       …                   Automatic  Active     GigabitEthernet0/0/0
```

All the leases go through G0/0/0: the requests come from the relay, not directly from the clients.

**2. The relay.**

```
R-HOSTEL# show ip interface GigabitEthernet0/0/1.210 | include Helper
  Helper address is 10.64.10.194
```

**3. The paths.** From PC-ROOM2 (`10.64.10.10` or `.11`):

| Test | Expected result |
| --- | --- |
| `ping 10.64.10.1` | replies: it is the gateway |
| `ping 10.64.10.135` | replies: the printer, through the router |
| `tracert 10.64.10.194` | two lines: `10.64.10.1`, then `10.64.10.194` |
| `ping 10.64.10.210` | replies: the switches have a gateway |

It is not good that a guest can reach the management addresses of the switches, but this is the network you built: inter-VLAN routing opens **all** the paths. Closing them is the job of ACLs, in [F.6](#f_6).

<details>
<summary>Complete solution</summary>

```
hostname R-HOSTEL
!
interface GigabitEthernet0/0/1
 description TRUNK to SW-HOSTEL Gi0/1
 no shutdown
!
interface GigabitEthernet0/0/1.210
 encapsulation dot1Q 210
 ip address 10.64.10.1 255.255.255.128
 ip helper-address 10.64.10.194
!
interface GigabitEthernet0/0/1.220
 encapsulation dot1Q 220
 ip address 10.64.10.129 255.255.255.192
 ip helper-address 10.64.10.194
!
interface GigabitEthernet0/0/1.230
 encapsulation dot1Q 230
 ip address 10.64.10.193 255.255.255.240
!
interface GigabitEthernet0/0/1.290
 encapsulation dot1Q 290
 ip address 10.64.10.209 255.255.255.240
```

```
hostname R-SERVICES
!
ip dhcp excluded-address 10.64.10.1 10.64.10.9
ip dhcp excluded-address 10.64.10.129 10.64.10.139
!
ip dhcp pool ROOMS
 network 10.64.10.0 255.255.255.128
 default-router 10.64.10.1
!
ip dhcp pool RECEPTION
 network 10.64.10.128 255.255.255.192
 default-router 10.64.10.129
!
interface GigabitEthernet0/0/0
 ip address 10.64.10.194 255.255.255.240
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.64.10.193
```

```
hostname SW-HOSTEL
!
vlan 210
 name ROOMS
vlan 220
 name RECEPTION
vlan 230
 name SERVICES
vlan 290
 name MGMT
vlan 900
 name NATIVE
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 210
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 220
!
interface FastEthernet0/21
 switchport mode access
 switchport access vlan 230
!
interface GigabitEthernet0/1
 description TRUNK to R-HOSTEL G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 210,220,230,290,900
 switchport mode trunk
!
interface GigabitEthernet0/2
 description TRUNK to SW-FLOOR Gi0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 210,290,900
 switchport mode trunk
!
interface Vlan290
 ip address 10.64.10.210 255.255.255.240
 no shutdown
!
ip default-gateway 10.64.10.209
```

```
hostname SW-FLOOR
!
vlan 210
 name ROOMS
vlan 220
 name RECEPTION
vlan 230
 name SERVICES
vlan 290
 name MGMT
vlan 900
 name NATIVE
!
interface range FastEthernet0/1 - 20
 switchport mode access
 switchport access vlan 210
!
interface GigabitEthernet0/1
 description TRUNK to SW-HOSTEL Gi0/2
 switchport trunk native vlan 900
 switchport trunk allowed vlan 210,290,900
 switchport mode trunk
!
interface Vlan290
 ip address 10.64.10.211 255.255.255.240
 no shutdown
!
ip default-gateway 10.64.10.209
```

**Why it is done this way.**

- The relay goes where the **clients** are (`.210` and `.220`) and points to the **server**. It is not needed on `.230`: there, the server already receives the broadcasts.
- The server chooses the pool based on the *giaddr*, which the relay fills in with its own address: `10.64.10.1` for the rooms, `10.64.10.129` for reception.
- **How many addresses.** ROOMS is a /25: 126 hosts minus 9 excluded, **117**. RECEPTION is a /26: 62 hosts minus 11 excluded, **51**.
- **The question in step 6.** The server's replies go as unicasts to the giaddr, `10.64.10.1`, which for R-SERVICES is on **another** network: without a route, the server does not know where to send them, and the room gets no address even though the request had arrived.
- Native VLAN 900 has no hosts, and the router does not need a dedicated subinterface for it. If you want to write it anyway, it is `encapsulation dot1Q 900 native`.

**In Packet Tracer**, `| include` may be missing: use the full `show ip interface G0/0/1.210`. If the first DHCP attempt fails, wait for the switch ports to turn green and try again.

</details>

### Common mistakes

| Symptom | Likely cause | Reread |
| --- | --- | --- |
| The rooms have `169.254.x.x`, reception does not | `ip helper-address` forgotten on `.210` | [43.7](../lezioni/L43_dhcpv4.md#l43_7) |
| Nobody gets an address, but the ping from the router to the server succeeds | the return route is missing on R-SERVICES | [37.4](../lezioni/L37_statiche_ipv4.md#l37_4) |
| A PC gets `10.64.10.135`, the printer's address | excluded range too short | [43.5](../lezioni/L43_dhcpv4.md#l43_5) |
| `ip address` rejected on the subinterface | `encapsulation dot1Q` must be entered first | [36.3](../lezioni/L36_inter_vlan.md#l36_3) |
| Only the rooms on the second switch are cut off | VLAN 210 is not allowed between the two switches | [36.7](../lezioni/L36_inter_vlan.md#l36_7) |

---

<a id="f_3"></a>

## F.3 Radio Controvento: two paths, no loops

*With only the names of the commands · ●●○○○ · about 1 hour and 15 minutes · lessons L27–L32 · suggested file: `F3_radio.pkt`*

**Goal.** Predict an STP tree, change it on purpose, double a link with LACP, and protect the edge ports.

**Scenario.** Radio Controvento broadcasts live, 24 hours a day. Three switches form a triangle: `SW-CONTROL` and `SW-WAVE` are in the equipment room, joined by two Gigabit cables; `SW-NEWSROOM` is on the floor above, with one 100 Mbit/s cable to each of them. The newsroom traffic must go through SW-CONTROL, and the audio traffic through SW-WAVE. If one cable breaks, the other must be enough.

<a id="t-f03-01"></a>
**Table F.6 · T-F03-01** · links

| From | Port | To | Port |
| --- | --- | --- | --- |
| SW-CONTROL | Gi0/1 | SW-WAVE | Gi0/1 |
| SW-CONTROL | Gi0/2 | SW-WAVE | Gi0/2 |
| SW-CONTROL | Fa0/23 | SW-NEWSROOM | Fa0/23 |
| SW-WAVE | Fa0/24 | SW-NEWSROOM | Fa0/24 |
| PC-NEWS1 | Fa0 | SW-NEWSROOM | Fa0/1 |
| PC-NEWS2 | Fa0 | SW-WAVE | Fa0/1 |
| PC-MIX1 | Fa0 | SW-NEWSROOM | Fa0/11 |
| PC-MIX2 | Fa0 | SW-CONTROL | Fa0/11 |

<a id="f-f03-01"></a>
**Figure F.3**

![Three switches in a triangle, drawn twice. In VLAN 310 the root is SW-CONTROL, and SW-NEWSROOM blocks its port toward SW-WAVE; in VLAN 320 the root is SW-WAVE, and SW-NEWSROOM blocks its port toward SW-CONTROL.](../figure/F/F-F03-01.svg)

Two trees on the same triangle: SW-CONTROL is the root for VLAN 310, SW-WAVE for VLAN 320.

<a id="t-f03-02"></a>
**Table F.7 · T-F03-02** · addresses

| Device | Interface | VLAN | Address | Gateway |
| --- | --- | --- | --- | --- |
| PC-NEWS1 | Fa0 | 310 NEWSROOM | `10.93.31.11/24` | — |
| PC-NEWS2 | Fa0 | 310 NEWSROOM | `10.93.31.12/24` | — |
| PC-MIX1 | Fa0 | 320 AUDIO | `10.93.32.11/24` | — |
| PC-MIX2 | Fa0 | 320 AUDIO | `10.93.32.12/24` | — |

On all three switches: Fa0/1–10 in VLAN 310, Fa0/11–20 in VLAN 320. The trunks use native VLAN 900 and allow VLANs 310, 320, and 900.

### Tasks

1. **On paper, first.** Assume default priorities, Po1 already formed, and these MAC addresses: SW-CONTROL `00d0.ba11.3c00`, SW-WAVE `0060.2f44.1900`, SW-NEWSROOM `0001.6467.a200`. Which switch is the root for VLAN 310? Which port ends up blocked? Costs: 19 for a 100 Mbit/s cable, 3 for Po1 (2 Gbit/s).
2. **VLANs, access ports, and trunks** on all the switches: `vlan`, `switchport mode access`, `switchport access vlan`, `switchport mode trunk`, `switchport trunk native vlan`, `switchport trunk allowed vlan`.
3. **EtherChannel** between SW-CONTROL and SW-WAVE with LACP, with at least one side in active mode: `channel-group … mode …`. First, make the ports twins.
4. **Rapid PVST+** everywhere: `spanning-tree mode …`.
5. **The roots.** VLANs 310 and 900: root SW-CONTROL, backup SW-WAVE. VLAN 320: root SW-WAVE, backup SW-CONTROL. Use `spanning-tree vlan … priority …` with 24576 and 28672.
6. **The edge ports.** On Fa0/1–20 of all the switches: `spanning-tree portfast` and `spanning-tree bpduguard enable`.
7. **The faults.** One at a time, and each time predict the result first:
   - a. shut down Gi0/2 on SW-CONTROL;
   - b. bring Gi0/2 back up and shut down Fa0/23 on SW-CONTROL;
   - c. bring Fa0/23 back up and connect a fourth, brand-new switch to Fa0/5 of SW-NEWSROOM.

### Checks

**1. The channel.** On SW-CONTROL and on SW-WAVE:

```
SW-CONTROL# show etherchannel summary
…
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(P)
```

**2. The VLAN 310 tree, seen from the newsroom** (the MAC addresses in your file will be different; priorities, costs, and roles will not):

```
SW-NEWSROOM# show spanning-tree vlan 310

VLAN0310
  Spanning tree enabled protocol rstp
  Root ID    Priority    24886
             Address     00d0.ba11.3c00
             Cost        19
             Port        23 (FastEthernet0/23)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    33078  (priority 32768 sys-id-ext 310)
             Address     0001.6467.a200
             …

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/1               Desg FWD 19        128.1    P2p Edge
Fa0/23              Root FWD 19        128.23   P2p
Fa0/24              Altn BLK 19        128.24   P2p
```

**3. All the roles.**

<a id="t-f03-03"></a>
**Table F.8 · T-F03-03** · expected roles and costs

| Switch | VLAN 310: port roles | Cost to the root | VLAN 320: port roles | Cost to the root |
| --- | --- | --- | --- | --- |
| SW-CONTROL | root: Po1 Desg, Fa0/23 Desg | 0 | Po1 Root, Fa0/23 Desg | 3 |
| SW-WAVE | Po1 Root, Fa0/24 Desg | 3 | root: Po1 Desg, Fa0/24 Desg | 0 |
| SW-NEWSROOM | Fa0/23 Root, Fa0/24 **Altn** | 19 | Fa0/24 Root, Fa0/23 **Altn** | 19 |

**4. The traffic.** PC-NEWS1 → `10.93.31.12` and PC-MIX1 → `10.93.32.12` get replies. The newsroom's two cables are both working, each for one VLAN.

<details>
<summary>Complete solution</summary>

**Step 1.** The priorities are all the same (32768 + 310 = 33078), so the lowest MAC address decides: the root is **SW-NEWSROOM**, the switch with the slowest links. SW-CONTROL reaches it at cost 19 through Fa0/23 (through Po1 it would be 3 + 19 = 22), and SW-WAVE at cost 19 through Fa0/24. On Po1 the two sides have the same cost, 19, so the side with the lower bridge ID is designated: SW-WAVE. The blocked port is **Po1 on SW-CONTROL**, that is, the best link in the radio station. This is the reason for step 5.

```
hostname SW-CONTROL
!
spanning-tree mode rapid-pvst
spanning-tree vlan 310,900 priority 24576
spanning-tree vlan 320 priority 28672
!
vlan 310
 name NEWSROOM
vlan 320
 name AUDIO
vlan 900
 name NATIVE
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 310
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 320
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/23
 description TRUNK to SW-NEWSROOM Fa0/23
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
!
interface range GigabitEthernet0/1 - 2
 description Po1 to SW-WAVE
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
 channel-group 1 mode active
```

```
hostname SW-WAVE
!
spanning-tree mode rapid-pvst
spanning-tree vlan 310,900 priority 28672
spanning-tree vlan 320 priority 24576
!
vlan 310
 name NEWSROOM
vlan 320
 name AUDIO
vlan 900
 name NATIVE
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 310
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 320
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/24
 description TRUNK to SW-NEWSROOM Fa0/24
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
!
interface range GigabitEthernet0/1 - 2
 description Po1 to SW-CONTROL
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
 channel-group 1 mode active
```

```
hostname SW-NEWSROOM
!
spanning-tree mode rapid-pvst
!
vlan 310
 name NEWSROOM
vlan 320
 name AUDIO
vlan 900
 name NATIVE
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 310
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 320
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/23
 description TRUNK to SW-CONTROL Fa0/23
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
!
interface FastEthernet0/24
 description TRUNK to SW-WAVE Fa0/24
 switchport trunk native vlan 900
 switchport trunk allowed vlan 310,320,900
 switchport mode trunk
```

**Step 7.**

- **a.** `Gi0/2(D)`, but `Po1(SU)` stays up with one member. The cost of Po1 goes from 3 to 4, the cost of a single 1 Gbit/s cable; the roles do not change.
- **b.** On SW-NEWSROOM, Fa0/24 becomes the root port for VLAN 310, with cost 19 + 3 = **22**, in a very short time. VLAN 320 does not notice: it was already using that port.
- **c.** Fa0/5 goes **err-disabled** as soon as it receives the first BPDU. Remove the switch, then enter `shutdown` and `no shutdown` on the port.

**In Packet Tracer**, the cost of Po1 with two Gigabit cables is 3, as in Table F.8. If you read a value other than 4 with only one member, the roles still do not change: this is true for any cost lower than 19.

</details>

### Common mistakes

| Symptom | Likely cause | Reread |
| --- | --- | --- |
| `Po1(SD)` with the ports in `(I)` or `(s)`, depending on the version | `passive` on both sides | [32.3](../lezioni/L32_etherchannel.md#l32_3) |
| One port of the channel is `(s)` | the ports are not twins: different native VLAN or allowed VLANs | [32.4](../lezioni/L32_etherchannel.md#l32_4) |
| Same root for all the VLANs | priority entered without the right list of VLANs | [31.4](../lezioni/L31_rapid_pvst.md#l31_4) |
| Priority rejected | it is not a multiple of 4096 | [30.4](../lezioni/L30_stp.md#l30_4) |
| A port between switches goes err-disabled | BPDU Guard enabled on the trunks too | [31.6](../lezioni/L31_rapid_pvst.md#l31_6) |

---
<a id="f_4"></a>

## F.4 Monte Rovere Honey Farm: three sites and a backup path

*With a table to fill in · ●●●○○ · about 1 hour and 30 minutes · lessons L35, L37–L38 · suggested file: `F4_monte_rovere.pkt`*

**Goal.** Connect three sites using only static routes, in IPv4 and in IPv6, with a backup for every link between the sites, and with a single site providing Internet access.

**Scenario.** Monte Rovere Honey Farm has a main site with the offices, a honey house in the hills, where the honey is extracted, and a store in town. The three sites are connected in a triangle. The Internet comes in only at the main site, through the provider's box, which is a device on that site's LAN. The honey house and the store must stay connected to the network, and still reach the Internet, even if **one** of the three cables breaks.

To keep things simple, the provider here knows the company's private networks (you will add NAT in F.6), and “the Internet” is a single network, the one with SRV-WEB: `203.0.113.0/24` and `2001:db8:900d::/64`.

<a id="t-f04-01"></a>
**Table F.9 · T-F04-01** · links

| From | Port | To | Port |
| --- | --- | --- | --- |
| R-MAIN | G0/0/0 | R-HONEY | G0/0/0 |
| R-MAIN | G0/0/2 | R-STORE | G0/0/0 |
| R-HONEY | G0/0/1 | R-STORE | G0/0/1 |
| R-MAIN | G0/0/1 | SW-MAIN | Gi0/1 |
| PROVIDER | G0/0/1 | SW-MAIN | Gi0/2 |
| PC-MAIN | Fa0 | SW-MAIN | Fa0/1 |
| PC-HONEY | Fa0 | R-HONEY | G0/0/2 |
| PC-STORE | Fa0 | R-STORE | G0/0/2 |
| SRV-WEB | Fa0 | PROVIDER | G0/0/0 |

You need a GLC-T module in G0/0/2 of R-MAIN, R-HONEY, and R-STORE. `SW-MAIN` keeps its factory configuration.

<a id="f-f04-01"></a>
**Figure F.4**

![Three routers in a triangle: R-MAIN, R-HONEY, and R-STORE. R-MAIN reaches the Internet through PROVIDER, which is on its LAN. Between the sites, each router has a direct path and a backup path through the third router; toward SRV-WEB, however, R-MAIN has only the path through PROVIDER.](../figure/F/F-F04-01.svg)

The Monte Rovere triangle: the solid arrows are the main routes; the dashed one is the backup (floating route) between R-HONEY and R-MAIN. The other two backups go through the third router in the same way.

<a id="t-f04-02"></a>
**Table F.10 · T-F04-02** · addresses

| Device | Interface | IPv4 | IPv6 | Gateway |
| --- | --- | --- | --- | --- |
| R-MAIN | G0/0/1 | `10.41.1.1/24` | `2001:db8:a41:1::1/64` | — |
| R-MAIN | G0/0/0 | `10.41.255.1/30` | `2001:db8:a41:f1::1/64` | — |
| R-MAIN | G0/0/2 | `10.41.255.5/30` | `2001:db8:a41:f2::1/64` | — |
| R-HONEY | G0/0/2 | `10.41.2.1/24` | `2001:db8:a41:2::1/64` | — |
| R-HONEY | G0/0/0 | `10.41.255.2/30` | `2001:db8:a41:f1::2/64` | — |
| R-HONEY | G0/0/1 | `10.41.255.9/30` | `2001:db8:a41:f3::1/64` | — |
| R-STORE | G0/0/2 | `10.41.3.1/24` | `2001:db8:a41:3::1/64` | — |
| R-STORE | G0/0/0 | `10.41.255.6/30` | `2001:db8:a41:f2::2/64` | — |
| R-STORE | G0/0/1 | `10.41.255.10/30` | `2001:db8:a41:f3::2/64` | — |
| PROVIDER | G0/0/1 | `10.41.1.254/24` | `2001:db8:a41:1::fe/64` | — |
| PROVIDER | G0/0/0 | `203.0.113.1/24` | `2001:db8:900d::1/64` | — |
| PC-MAIN | Fa0 | `10.41.1.10/24` | `2001:db8:a41:1::10/64` | `10.41.1.1` and `2001:db8:a41:1::1` |
| PC-HONEY | Fa0 | `10.41.2.10/24` | `2001:db8:a41:2::10/64` | `10.41.2.1` and `2001:db8:a41:2::1` |
| PC-STORE | Fa0 | `10.41.3.10/24` | `2001:db8:a41:3::10/64` | `10.41.3.1` and `2001:db8:a41:3::1` |
| SRV-WEB | Fa0 | `203.0.113.80/24` | `2001:db8:900d::80/64` | `203.0.113.1` and `2001:db8:900d::1` |

**Already done for you: the provider.** Paste this configuration into PROVIDER and do not touch it again.

```
hostname PROVIDER
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 ip address 203.0.113.1 255.255.255.0
 ipv6 address 2001:db8:900d::1/64
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 10.41.1.254 255.255.255.0
 ipv6 address 2001:db8:a41:1::fe/64
 no shutdown
!
ip route 10.41.0.0 255.255.0.0 10.41.1.1
ipv6 route 2001:db8:a41::/48 2001:db8:a41:1::1
```

### Tasks

1. **Interfaces.** Configure the IPv4 and IPv6 addresses on the three routers, and check the links with a ping between neighbors. Watch out for one line that people always forget in IPv6.
2. **The table, before the commands.** Copy it into your notebook and fill it in. The distances: 1 for the main route, 5 for the backup.

   | Router | Destination | Main: next hop | Backup: next hop |
   | --- | --- | --- | --- |
   | R-MAIN | honey house LAN | | |
   | R-MAIN | store LAN | | |
   | R-MAIN | SRV-WEB network | | — |
   | R-HONEY | store LAN | | |
   | R-HONEY | everything else | | |
   | R-STORE | honey house LAN | | |
   | R-STORE | everything else | | |

3. **The IPv4 routes**, with only the next hop. One restriction: on R-MAIN, **no** default route, but a specific route to the SRV-WEB network. On R-HONEY and R-STORE, on the other hand, a default route is fine. Why this difference? Think about what happens to the route to `10.41.2.0/24` when its cable breaks, and answer before you look at the solution.
4. **The IPv6 routes**, with the same table and the same restriction: no `::/0` on R-MAIN. The next hops in the plan are global addresses: would link-local addresses work just as well?
5. **The fault.** Shut down G0/0/0 on R-MAIN. Look at the table on **all three** routers: on which ones does something change? Bring the interface back up, then break the other two cables, one at a time: each time, the three PCs and SRV-WEB must still be able to reach each other.

### Checks

**1. With all the cables working.**

```
R-MAIN# show ip route static
…
Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 8 subnets, 3 masks
S        10.41.2.0/24 [1/0] via 10.41.255.2
S        10.41.3.0/24 [1/0] via 10.41.255.6
S     203.0.113.0/24 [1/0] via 10.41.1.254
```

```
R-HONEY# show ipv6 route static
…
S   ::/0 [1/0]
     via 2001:DB8:A41:F1::1
S   2001:DB8:A41:3::/64 [1/0]
     via 2001:DB8:A41:F3::2
```

`tracert 203.0.113.80` from PC-HONEY: `10.41.2.1`, `10.41.255.1`, `10.41.1.254`, `203.0.113.80`.

**2. With G0/0/0 on R-MAIN shut down.**

```
R-MAIN# show ip route static
…
      10.0.0.0/8 is variably subnetted, 6 subnets, 3 masks
S        10.41.2.0/24 [5/0] via 10.41.255.6
S        10.41.3.0/24 [1/0] via 10.41.255.6
S     203.0.113.0/24 [1/0] via 10.41.1.254
```

`tracert 203.0.113.80` from PC-HONEY has one more line: `10.41.2.1`, `10.41.255.10`, `10.41.255.5`, `10.41.1.254`, `203.0.113.80`. The path is the same in IPv6 toward `2001:db8:900d::80`. If your version of Packet Tracer does not accept the word `static`, use `show ip route` or `show ipv6 route` and read the `S` lines.

**3. With the cable between R-HONEY and R-STORE broken.** The two remote PCs talk to each other through R-MAIN: `tracert 10.41.3.10` from PC-HONEY gives `10.41.2.1`, `10.41.255.1`, `10.41.255.6`, `10.41.3.10`. On those two routers, the route to the other LAN may change to `[5/0]`, or the old one may stay: the result is the same, and the solution explains why.

<details>
<summary>Complete solution</summary>

| Router | Destination | Main | Backup |
| --- | --- | --- | --- |
| R-MAIN | honey house LAN | `10.41.255.2` | `10.41.255.6` |
| R-MAIN | store LAN | `10.41.255.6` | `10.41.255.2` |
| R-MAIN | SRV-WEB network | `10.41.1.254` | — |
| R-HONEY | store LAN | `10.41.255.10` | `10.41.255.1` |
| R-HONEY | everything else | `10.41.255.1` | `10.41.255.10` |
| R-STORE | honey house LAN | `10.41.255.9` | `10.41.255.5` |
| R-STORE | everything else | `10.41.255.5` | `10.41.255.9` |

```
hostname R-MAIN
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 description To R-HONEY G0/0/0
 ip address 10.41.255.1 255.255.255.252
 ipv6 address 2001:db8:a41:f1::1/64
 no shutdown
!
interface GigabitEthernet0/0/1
 description LAN main site
 ip address 10.41.1.1 255.255.255.0
 ipv6 address 2001:db8:a41:1::1/64
 no shutdown
!
interface GigabitEthernet0/0/2
 description To R-STORE G0/0/0
 ip address 10.41.255.5 255.255.255.252
 ipv6 address 2001:db8:a41:f2::1/64
 no shutdown
!
ip route 203.0.113.0 255.255.255.0 10.41.1.254
ip route 10.41.2.0 255.255.255.0 10.41.255.2
ip route 10.41.2.0 255.255.255.0 10.41.255.6 5
ip route 10.41.3.0 255.255.255.0 10.41.255.6
ip route 10.41.3.0 255.255.255.0 10.41.255.2 5
!
ipv6 route 2001:db8:900d::/64 2001:db8:a41:1::fe
ipv6 route 2001:db8:a41:2::/64 2001:db8:a41:f1::2
ipv6 route 2001:db8:a41:2::/64 2001:db8:a41:f2::2 5
ipv6 route 2001:db8:a41:3::/64 2001:db8:a41:f2::2
ipv6 route 2001:db8:a41:3::/64 2001:db8:a41:f1::2 5
```

```
hostname R-HONEY
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 description To R-MAIN G0/0/0
 ip address 10.41.255.2 255.255.255.252
 ipv6 address 2001:db8:a41:f1::2/64
 no shutdown
!
interface GigabitEthernet0/0/1
 description To R-STORE G0/0/1
 ip address 10.41.255.9 255.255.255.252
 ipv6 address 2001:db8:a41:f3::1/64
 no shutdown
!
interface GigabitEthernet0/0/2
 description LAN honey house
 ip address 10.41.2.1 255.255.255.0
 ipv6 address 2001:db8:a41:2::1/64
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.41.255.1
ip route 0.0.0.0 0.0.0.0 10.41.255.10 5
ip route 10.41.3.0 255.255.255.0 10.41.255.10
ip route 10.41.3.0 255.255.255.0 10.41.255.1 5
!
ipv6 route ::/0 2001:db8:a41:f1::1
ipv6 route ::/0 2001:db8:a41:f3::2 5
ipv6 route 2001:db8:a41:3::/64 2001:db8:a41:f3::2
ipv6 route 2001:db8:a41:3::/64 2001:db8:a41:f1::1 5
```

```
hostname R-STORE
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 description To R-MAIN G0/0/2
 ip address 10.41.255.6 255.255.255.252
 ipv6 address 2001:db8:a41:f2::2/64
 no shutdown
!
interface GigabitEthernet0/0/1
 description To R-HONEY G0/0/1
 ip address 10.41.255.10 255.255.255.252
 ipv6 address 2001:db8:a41:f3::2/64
 no shutdown
!
interface GigabitEthernet0/0/2
 description LAN store
 ip address 10.41.3.1 255.255.255.0
 ipv6 address 2001:db8:a41:3::1/64
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.41.255.5
ip route 0.0.0.0 0.0.0.0 10.41.255.9 5
ip route 10.41.2.0 255.255.255.0 10.41.255.9
ip route 10.41.2.0 255.255.255.0 10.41.255.5 5
!
ipv6 route ::/0 2001:db8:a41:f2::1
ipv6 route ::/0 2001:db8:a41:f3::1 5
ipv6 route 2001:db8:a41:2::/64 2001:db8:a41:f3::1
ipv6 route 2001:db8:a41:2::/64 2001:db8:a41:f2::1 5
```

**The answers.**

- **The forgotten line** is `ipv6 unicast-routing`: without it, the interfaces have their addresses, but the router does not forward IPv6 packets.
- **Why R-MAIN has no default route.** Imagine `ip route 0.0.0.0 0.0.0.0 10.41.1.254` on R-MAIN, and the cable to the honey house broken. The main route says “for `10.41.2.0/24`, go through `10.41.255.2`”. The connected network that led to `10.41.255.2` is gone, but the default route “leads” to any address, so the recursive lookup may find that one. Then the main route **stays** in the table, the backup does not enter it, and the packets for the honey house go to the provider, which sends them back to R-MAIN, and so on, back and forth. Without a default route, nothing can mislead the lookup: when the cable goes down, the next hop is no longer reachable, the main route leaves, and the backup enters.
- **Why a default route is fine on the two remote routers.** If the cable between them breaks, R-HONEY's route to the store really can stay in the table, resolved through the default route. But the default route leads to R-MAIN, which is exactly the backup path: the packets arrive anyway. On R-MAIN, by contrast, the default route leads out of the triangle.
- **What about a real network?** There, R-MAIN does need a default route to the Internet. In that case you write the interface **and** the next hop, for example `ip route 10.41.2.0 255.255.255.0 GigabitEthernet0/0/0 10.41.255.2`: when the interface goes down, the route is certain to leave the table, with or without a default route ([37.6](../lezioni/L37_statiche_ipv4.md#l37_6)). Packet Tracer **does not accept** this form in IPv4: that is why here you remove the cause instead.
- **Link-local addresses** would work just as well as next hops, but with them the exit interface is required. Here the next hops are global: they are easier to read in the tables and are the safest form in the simulator.
- **Step 5.** With G0/0/0 on R-MAIN shut down, R-MAIN changes (the honey house LAN) and R-HONEY changes (the default route becomes `[5/0]` via `10.41.255.10`; the store LAN stays as it was). **R-STORE does not change**: its main routes use the other two cables. The backup works because it is configured at **both** ends of the broken cable.

**Want to see the mistake for yourself?** On a copy of the file, add to R-MAIN the default route toward `10.41.1.254`, shut down G0/0/0, and look at the line for `10.41.2.0/24`. If it stays `[1/0] via 10.41.255.2`, the ping to the honey house fails, and this is the trap just described; if it changes to `[5/0]`, your version removes the route. The behavior can change from one version to another: a good design works in both cases.

</details>

### Common mistakes

| Symptom | Likely cause | Reread |
| --- | --- | --- |
| The ping leaves one site and “doesn't come back” | the route on the other side is missing | [37.4](../lezioni/L37_statiche_ipv4.md#l37_4) |
| The two routes to the same network appear together | distance 5 forgotten on the backup | [37.7](../lezioni/L37_statiche_ipv4.md#l37_7) |
| On R-MAIN, with the cable broken, the old route stays and the ping fails | a default route on R-MAIN: in some versions the next hop can be resolved through it | [37.6](../lezioni/L37_statiche_ipv4.md#l37_6) |
| In IPv6, only the PC's own gateway replies | `ipv6 unicast-routing` missing, or routes only in IPv4 | [38.6](../lezioni/L38_statiche_ipv6.md#l38_6) |
| Packets bounce between two routers until the TTL runs out | a backup route points to a router that sends them back | [37.4](../lezioni/L37_statiche_ipv4.md#l37_4) |

---

<a id="f_5"></a>

## F.5 Valcupa Consortium: OSPF chooses, but you guide it

*With separate hints · ●●●○○ · about 1 hour and 30 minutes · lessons L37, L39–L40 · suggested file: `F5_valcupa.pkt`*

**Goal.** Configure OSPF in area 0 on a network with a shared segment and a point-to-point link, decide which router becomes the DR, correct the costs, and advertise the way out to the Internet.

**Scenario.** The Valcupa Consortium runs the water supply of a valley. Three plants are connected to the consortium's Gigabit ring, represented here by a switch. Between the North plant and the South plant there is also an old **100 Mbit/s** radio link, which must be used **only** as a backup. The Internet comes in at the Center plant.

<a id="t-f05-01"></a>
**Table F.11 · T-F05-01** · links

| From | Port | To | Port |
| --- | --- | --- | --- |
| R-CENTER | G0/0/0 | SW-RING | Fa0/1 |
| R-NORTH | G0/0/0 | SW-RING | Fa0/2 |
| R-SOUTH | G0/0/0 | SW-RING | Fa0/3 |
| R-NORTH | G0/0/2 | R-SOUTH | G0/0/2 |
| R-CENTER | G0/0/2 | PROVIDER | G0/0/0 |
| PC-CENTER | Fa0 | R-CENTER | G0/0/1 |
| PC-NORTH | Fa0 | R-NORTH | G0/0/1 |
| PC-SOUTH | Fa0 | R-SOUTH | G0/0/1 |
| SRV-WEATHER | Fa0 | PROVIDER | G0/0/1 |

You need a GLC-T module in G0/0/2 of the consortium's three routers. `SW-RING` keeps its factory configuration.

**One difference from reality.** The Fa ports of the 2960 and the network cards of the PCs run at 100 Mbit/s, and a router may calculate the OSPF cost from the negotiated speed. In the scenario, however, the ring and the LANs are Gigabit. That is why, after changing the reference, the tasks have you **set the costs by hand** with `ip ospf cost`: the costs of the scenario then apply, whatever the speed of the cable in the simulator.

<a id="f-f05-01"></a>
**Figure F.5**

![Three routers connected to the same switch: R-CENTER is the DR, R-NORTH is the BDR, and R-SOUTH does not take part in the election. R-NORTH and R-SOUTH also have a direct radio link with cost 100. R-CENTER is connected to the provider.](../figure/F/F-F05-01.svg)

The shared segment with its DR and, below it, the backup radio link between North and South.

<a id="t-f05-02"></a>
**Table F.12 · T-F05-02** · addresses

| Device | Interface | Address | Gateway |
| --- | --- | --- | --- |
| R-CENTER | G0/0/0 | `10.120.0.1/29` | — |
| R-CENTER | G0/0/1 | `10.120.16.1/23` | — |
| R-CENTER | G0/0/2 | `198.51.100.18/30` | — |
| R-NORTH | G0/0/0 | `10.120.0.2/29` | — |
| R-NORTH | G0/0/1 | `10.120.32.1/25` | — |
| R-NORTH | G0/0/2 | `10.120.0.9/30` | — |
| R-SOUTH | G0/0/0 | `10.120.0.3/29` | — |
| R-SOUTH | G0/0/1 | `10.120.48.1/26` | — |
| R-SOUTH | G0/0/2 | `10.120.0.10/30` | — |
| PROVIDER | G0/0/0 | `198.51.100.17/30` | — |
| PROVIDER | G0/0/1 | `203.0.113.49/28` | — |
| PC-CENTER | Fa0 | `10.120.17.10/23` | `10.120.16.1` |
| PC-NORTH | Fa0 | `10.120.32.10/25` | `10.120.32.1` |
| PC-SOUTH | Fa0 | `10.120.48.10/26` | `10.120.48.1` |
| SRV-WEATHER | Fa0 | `203.0.113.50/28` | `203.0.113.49` |

Router IDs: `10.120.255.1` (Center), `.2` (North), `.3` (South).

**Already done for you: the provider**, which, to keep things simple, knows the consortium's networks.

```
hostname PROVIDER
!
interface GigabitEthernet0/0/0
 ip address 198.51.100.17 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 203.0.113.49 255.255.255.240
 no shutdown
!
ip route 10.120.0.0 255.255.0.0 198.51.100.18
```

### Tasks

1. Configure the interfaces of the consortium's three routers.
2. Turn on OSPF, process 1, area 0, with `network` commands that enable it on **exactly** the internal interfaces, each command with the wildcard of its own prefix. The network toward the provider must not be part of OSPF. Make the LAN interfaces passive.
3. R-CENTER must be the DR of the shared segment and R-NORTH the BDR; R-SOUTH must not be able to become either one.
4. The radio link connects only two routers: configure it accordingly, and declare its real speed with `bandwidth`. In Packet Tracer, after changing the network type at both ends, save with `copy running-config startup-config` and restart R-NORTH and R-SOUTH with `reload`: the neighbors may not come back up on their own.
5. Look at R-NORTH's table. How does it reach R-SOUTH's LAN? Is that what the consortium wants? If not, correct the **reference** that OSPF uses to measure, with the same value on all the routers, and work out in your notebook the three costs that result: ring, LAN, radio link. Then set them on the interfaces with `ip ospf cost`, so that you have exactly those values in the simulator too.
6. All the plants must reach the Internet through the Center, with no static routes on North or South.
7. **The fault.** Shut down G0/0/0 on R-NORTH. Using the costs, predict the new path to R-SOUTH's LAN and to R-CENTER's LAN, then check.

<details>
<summary>Hint for step 2</summary>

The wildcard is the mask subtracted from `255.255.255.255`: with a /23, the last octet is not the only one that “moves”. Reread the table in [39.7](../lezioni/L39_ospf.md#l39_7).

</details>

<details>
<summary>Hint for step 3</summary>

Priorities change the **next** election, not one that has already taken place. If the roles are already assigned, you need `clear ip ospf process`, first on the current DR and then, if necessary, on the BDR: [40.4](../lezioni/L40_ospf_reti.md#l40_4).

</details>

<details>
<summary>Hint for step 5</summary>

With the default reference, 100 Mbit/s and 1 Gbit/s have the same cost. You correct this on **all** the routers, with a reference of 10,000. The cost is the reference divided by the bandwidth, and in the scenario the bandwidth of the ring and of the LANs is 1000 Mbit/s: [39.5](../lezioni/L39_ospf.md#l39_5).

</details>

### Checks

**1. R-SOUTH's neighbors** (the order of the lines may be different):

```
R-SOUTH# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.120.255.1    200   FULL/DR         00:00:34    10.120.0.1      GigabitEthernet0/0/0
10.120.255.2    100   FULL/BDR        00:00:37    10.120.0.2      GigabitEthernet0/0/0
10.120.255.2      0   FULL/  -        00:00:32    10.120.0.9      GigabitEthernet0/0/2
```

R-NORTH appears twice: it is a neighbor on two different networks. For the radio link, the *Pri* column may show 0 or 1, depending on the version: there is no election there, so it does not matter.

**2. R-NORTH's costs.**

```
R-NORTH# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0/2      1     0               10.120.0.9/30      100   P2P   1/1
Gi0/0/1      1     0               10.120.32.1/25     10    DR    0/0
Gi0/0/0      1     0               10.120.0.2/29      10    BDR   2/2
```

In Packet Tracer, the state of G0/0/2 may appear as `POINT` instead of `P2P`, and the last column may say `0/0` even when the neighbors are up: to count them, trust `show ip ospf neighbor`.

On R-CENTER, the same command shows only Gi0/0/0 and Gi0/0/1: the interface toward the provider is not part of OSPF. To see that the LANs are passive, use `show ip protocols` on each router and look under `Passive Interface(s)`.

**3. R-NORTH's table.**

```
R-NORTH# show ip route ospf
…
Gateway of last resort is 10.120.0.1 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 10.120.0.1, 00:03:12, GigabitEthernet0/0/0
      10.0.0.0/8 is variably subnetted, 8 subnets, 6 masks
O        10.120.16.0/23 [110/20] via 10.120.0.1, 00:03:12, GigabitEthernet0/0/0
O        10.120.48.0/26 [110/20] via 10.120.0.3, 00:03:12, GigabitEthernet0/0/0
```

**4. With G0/0/0 on R-NORTH shut down.**

```
R-NORTH# show ip route ospf
…
O*E2  0.0.0.0/0 [110/1] via 10.120.0.10, 00:00:09, GigabitEthernet0/0/2
      10.0.0.0/8 is variably subnetted, 7 subnets, 6 masks
O        10.120.0.0/29 [110/110] via 10.120.0.10, 00:00:09, GigabitEthernet0/0/2
O        10.120.16.0/23 [110/120] via 10.120.0.10, 00:00:09, GigabitEthernet0/0/2
O        10.120.48.0/26 [110/110] via 10.120.0.10, 00:00:09, GigabitEthernet0/0/2
```

In both cases PC-NORTH reaches `203.0.113.50`.

<details>
<summary>Complete solution</summary>

```
hostname R-CENTER
!
interface GigabitEthernet0/0/0
 description RING
 ip address 10.120.0.1 255.255.255.248
 ip ospf cost 10
 ip ospf priority 200
 no shutdown
!
interface GigabitEthernet0/0/1
 description LAN Center
 ip address 10.120.16.1 255.255.254.0
 ip ospf cost 10
 no shutdown
!
interface GigabitEthernet0/0/2
 description To PROVIDER
 ip address 198.51.100.18 255.255.255.252
 no shutdown
!
router ospf 1
 router-id 10.120.255.1
 auto-cost reference-bandwidth 10000
 network 10.120.0.0 0.0.0.7 area 0
 network 10.120.16.0 0.0.1.255 area 0
 passive-interface GigabitEthernet0/0/1
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 198.51.100.17
```

```
hostname R-NORTH
!
interface GigabitEthernet0/0/0
 description RING
 ip address 10.120.0.2 255.255.255.248
 ip ospf cost 10
 ip ospf priority 100
 no shutdown
!
interface GigabitEthernet0/0/1
 description LAN North
 ip address 10.120.32.1 255.255.255.128
 ip ospf cost 10
 no shutdown
!
interface GigabitEthernet0/0/2
 description RADIO LINK to R-SOUTH
 bandwidth 100000
 ip address 10.120.0.9 255.255.255.252
 ip ospf cost 100
 ip ospf network point-to-point
 no shutdown
!
router ospf 1
 router-id 10.120.255.2
 auto-cost reference-bandwidth 10000
 network 10.120.0.0 0.0.0.7 area 0
 network 10.120.0.8 0.0.0.3 area 0
 network 10.120.32.0 0.0.0.127 area 0
 passive-interface GigabitEthernet0/0/1
```

```
hostname R-SOUTH
!
interface GigabitEthernet0/0/0
 description RING
 ip address 10.120.0.3 255.255.255.248
 ip ospf cost 10
 ip ospf priority 0
 no shutdown
!
interface GigabitEthernet0/0/1
 description LAN South
 ip address 10.120.48.1 255.255.255.192
 ip ospf cost 10
 no shutdown
!
interface GigabitEthernet0/0/2
 description RADIO LINK to R-NORTH
 bandwidth 100000
 ip address 10.120.0.10 255.255.255.252
 ip ospf cost 100
 ip ospf network point-to-point
 no shutdown
!
router ospf 1
 router-id 10.120.255.3
 auto-cost reference-bandwidth 10000
 network 10.120.0.0 0.0.0.7 area 0
 network 10.120.0.8 0.0.0.3 area 0
 network 10.120.48.0 0.0.0.63 area 0
 passive-interface GigabitEthernet0/0/1
```

**Step 5.** With the default reference (100 Mbit/s), every interface costs 1, including the radio link: R-NORTH sees **two** `[110/2]` paths to R-SOUTH's LAN and splits the traffic, half of it over the radio. With the reference at 10,000, the segment costs 10,000 ÷ 1000 = 10 and the radio link 10,000 ÷ 100 = 100, the same values you set with `ip ospf cost`: the path over the ring costs 10 + 10 = **20**, the one over the radio 100 + 10 = **110**. The radio path stays out of the table, ready to take over.

**Step 7.** To R-SOUTH's LAN: 100 (radio) + 10 (LAN) = **110**. To R-CENTER's LAN: 100 + 10 (ring, from R-SOUTH) + 10 (LAN) = **120**. The default route stays at metric 1, because an E2 route does not add the internal costs; its next hop, however, follows the new path.

**The way back.** R-CENTER does the same recalculation in the other direction: R-NORTH's LAN is now reached through `10.120.0.3`, with cost 10 + 100 + 10 = 120.

**Why both, the reference and the costs?** In a real network, the reference is enough: the router knows the bandwidth of its interfaces. Here the ports of the switch and of the PCs run at 100 Mbit/s, and the cost calculated by the simulator may not be the one in the scenario. `ip ospf cost` takes precedence over the calculation and removes the doubt.

**In Packet Tracer**, if your version rejects `ip ospf network point-to-point`, the lab still works: there will be a DR and a BDR on the radio link, and the costs do not change.

</details>

### Common mistakes

| Symptom | Likely cause | Reread |
| --- | --- | --- |
| No neighbors on the segment | wrong wildcard, or G0/0/0 made passive by mistake | [39.7](../lezioni/L39_ospf.md#l39_7) |
| R-CENTER is not the DR despite its priority of 200 | the election had already taken place | [40.4](../lezioni/L40_ospf_reti.md#l40_4) |
| On the radio link the neighbor may even be `FULL`, but when the ring cable breaks, the routes over the radio are missing | different network types at the two ends | [40.6](../lezioni/L40_ospf_reti.md#l40_6) |
| Costs different from the expected ones | reference changed only on some routers, or `ip ospf cost` forgotten on an interface | [39.5](../lezioni/L39_ospf.md#l39_5) |
| The neighbor on the radio link does not come back after `point-to-point` | in Packet Tracer you need to save and restart the two routers | [40.9](../lezioni/L40_ospf_reti.md#l40_9) |
| North and South have no `O*E2` | on R-CENTER, `default-information originate` or the static default route is missing | [39.7](../lezioni/L39_ospf.md#l39_7) |

---

<a id="f_6"></a>

## F.6 Pervinca Gallery: who gets out, who gets in, who stays out

*Just one tip · ●●●●○ · about 1 hour and 45 minutes · lessons L25, L36, L45, L55–L56 · suggested file: `F6_pervinca.pkt`*

**Goal.** Translate addresses toward the Internet, publish a server, and filter traffic at four points, with standard and extended ACLs, without blocking what is needed.

**Scenario.** The Pervinca Gallery has three networks: the office, the workstations for visitors, and a server with the catalog of the artworks, which must also be visible from the Internet. A fourth VLAN is used to manage the switch. The provider has assigned the block `203.0.113.0/29`: `.1` belongs to the provider, `.2` to the gallery's router, and `.3` is for the catalog.

<a id="t-f06-01"></a>
**Table F.13 · T-F06-01** · links

| From | Port | To | Port |
| --- | --- | --- | --- |
| R-GALLERY | G0/0/1 | SW-GALLERY | Gi0/1 |
| R-GALLERY | G0/0/0 | PROVIDER | G0/0/0 |
| PROVIDER | G0/0/1 | SW-INTERNET | Gi0/1 |
| PC-ADMIN | Fa0 | SW-GALLERY | Fa0/1 |
| PC-OFFICE | Fa0 | SW-GALLERY | Fa0/2 |
| PC-VISIT | Fa0 | SW-GALLERY | Fa0/11 |
| SRV-ARTWORKS | Fa0 | SW-GALLERY | Fa0/21 |
| SRV-EXTERNAL | Fa0 | SW-INTERNET | Fa0/1 |
| PC-EXTERNAL | Fa0 | SW-INTERNET | Fa0/2 |

<a id="f-f06-01"></a>
**Figure F.6**

![The gallery's router with four internal networks on the left and the Internet on the right. The office, visitor, and catalog networks are inside for NAT; the management network is not. One inbound ACL filters the visitors, one outbound ACL protects management, one protects the router's VTY lines, and one, inbound on the Internet side, lets through only the catalog traffic and the replies.](../figure/F/F-F06-01.svg)

The four control points on R-GALLERY: visitors, management, VTY lines, and the Internet. An identical ACL 5 is also on the VTY lines of SW-GALLERY.

<a id="t-f06-02"></a>
**Table F.14 · T-F06-02** · addresses

| Device | Interface | VLAN | Address | Gateway |
| --- | --- | --- | --- | --- |
| R-GALLERY | G0/0/1.610 | 610 OFFICE | `172.28.61.1/26` | — |
| R-GALLERY | G0/0/1.620 | 620 VISITORS | `172.28.62.1/24` | — |
| R-GALLERY | G0/0/1.630 | 630 CATALOG | `172.28.63.1/29` | — |
| R-GALLERY | G0/0/1.690 | 690 MGMT | `172.28.69.1/28` | — |
| R-GALLERY | G0/0/0 | — | `203.0.113.2/29` | — |
| SW-GALLERY | Vlan690 | 690 MGMT | `172.28.69.2/28` | `172.28.69.1` |
| PC-ADMIN | Fa0 | 610 OFFICE | `172.28.61.10/26` | `172.28.61.1` |
| PC-OFFICE | Fa0 | 610 OFFICE | `172.28.61.11/26` | `172.28.61.1` |
| PC-VISIT | Fa0 | 620 VISITORS | `172.28.62.50/24` | `172.28.62.1` |
| SRV-ARTWORKS | Fa0 | 630 CATALOG | `172.28.63.2/29` | `172.28.63.1` |
| PROVIDER | G0/0/0 | — | `203.0.113.1/29` | — |
| PROVIDER | G0/0/1 | — | `198.51.100.1/24` | — |
| SRV-EXTERNAL | Fa0 | — | `198.51.100.80/24` | `198.51.100.1` |
| PC-EXTERNAL | Fa0 | — | `198.51.100.50/24` | `198.51.100.1` |

**Already in place.** The **HTTP** service is on (*Services → HTTP*) on SRV-ARTWORKS and SRV-EXTERNAL. `SW-INTERNET` keeps its factory configuration. The provider has no routes to the private networks:

```
hostname PROVIDER
!
interface GigabitEthernet0/0/0
 ip address 203.0.113.1 255.255.255.248
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
```

### Tasks

1. **The foundation.** VLANs, ports (Fa0/1–10 office, 11–20 visitors, 21 catalog), trunk with native VLAN 900, subinterfaces, default route, and SSH on R-GALLERY and SW-GALLERY, with the user `tech`. From PC-ADMIN, everything internal must reply.
2. **PAT.** The office and the visitors use the Internet with the address of G0/0/0. Use a numbered standard ACL as the list. The catalog and management networks must not be in that list.
3. **Static NAT.** From the Internet, the catalog opens at `http://203.0.113.3`.
4. **The visitors** may: open the catalog over HTTP at its **internal** address, ping their own gateway, and go out to the Internet. Nothing else: no other internal network, no other service on the server. One named extended ACL.
5. **The management network** can be reached only from the office. One named **standard** ACL, in the right place for a standard ACL.
6. **The VTY lines** of R-GALLERY and SW-GALLERY accept SSH only from PC-ADMIN.
7. **From the Internet**, only this gets in: HTTP connections to the catalog, and the replies to TCP connections and pings started from inside.

> **The tip.** Add one ACL at a time and, **before** you apply it, run it on paper with at least two flows that must get through and two that must not, in both directions. If you apply them all together, you will not know which one is wrong.

### Checks

<a id="t-f06-03"></a>
**Table F.15 · T-F06-03** · acceptance testing

| No. | From | To | Expected result |
| --- | --- | --- | --- |
| 1 | PC-OFFICE | `http://198.51.100.80` | opens |
| 2 | PC-OFFICE | `ping 198.51.100.80` | replies |
| 3 | PC-VISIT | `http://198.51.100.80` | opens |
| 4 | PC-VISIT | `http://172.28.63.2` | opens |
| 5 | PC-VISIT | `ping 172.28.63.2` | blocked |
| 6 | PC-VISIT | `ping 172.28.62.1` | replies |
| 7 | PC-VISIT | `ping 172.28.61.11` | blocked |
| 8 | PC-VISIT | `ping 172.28.69.2` | blocked |
| 9 | PC-ADMIN | `ssh -l tech 172.28.69.2` | logs in |
| 10 | PC-OFFICE | `ssh -l tech 172.28.69.2` | refused |
| 11 | PC-OFFICE | `ping 172.28.69.2` | replies |
| 12 | PC-EXTERNAL | `http://203.0.113.3` | opens |
| 13 | PC-EXTERNAL | `ping 203.0.113.3` | blocked |
| 14 | PC-EXTERNAL | `ssh -l tech 203.0.113.2` | blocked |
| 15 | PC-VISIT | `ssh -l tech 203.0.113.2` | refused |

Test 15 is the one people forget: for the visitors, the router's public address **is** “the Internet”, so their ACL lets it through. What stops them is the ACL on the VTY lines.

Finish with four quick checks. From PC-ADMIN, `ssh -l tech 172.28.61.1` logs in to R-GALLERY; the same command from PC-OFFICE is refused. From SRV-ARTWORKS, `ping 172.28.69.2` is blocked: management can be reached only from the office. Finally, `show access-lists 1` has only two entries, office and visitors.

**The NAT table**, after tests 1, 3, and 12 (your ports will be different):

```
R-GALLERY# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
---  203.0.113.3           172.28.63.2           ---                   ---
tcp  203.0.113.2:1026      172.28.61.11:1026     198.51.100.80:80      198.51.100.80:80
tcp  203.0.113.2:1027      172.28.62.50:1027     198.51.100.80:80      198.51.100.80:80
tcp  203.0.113.3:80        172.28.63.2:80        198.51.100.50:1025    198.51.100.50:1025
```

**The counters** (your numbers will be different):

```
R-GALLERY# show access-lists VISITORS-IN
Extended IP access list VISITORS-IN
    10 permit tcp 172.28.62.0 0.0.0.255 host 172.28.63.2 eq www (9 matches)
    20 permit icmp 172.28.62.0 0.0.0.255 host 172.28.62.1 echo (4 matches)
    30 deny ip 172.28.62.0 0.0.0.255 172.28.0.0 0.0.255.255 (12 matches)
    40 permit ip 172.28.62.0 0.0.0.255 any (11 matches)
```

<details>
<summary>Complete solution</summary>

```
hostname R-GALLERY
!
enable secret Example-Enable-1
username tech privilege 15 secret Example-Tech-1
ip domain-name pervinca.example
!
interface GigabitEthernet0/0/0
 description To PROVIDER
 ip address 203.0.113.2 255.255.255.248
 ip nat outside
 ip access-group INTERNET-IN in
 no shutdown
!
interface GigabitEthernet0/0/1
 description Trunk to SW-GALLERY Gi0/1
 no shutdown
!
interface GigabitEthernet0/0/1.610
 encapsulation dot1Q 610
 ip address 172.28.61.1 255.255.255.192
 ip nat inside
!
interface GigabitEthernet0/0/1.620
 encapsulation dot1Q 620
 ip address 172.28.62.1 255.255.255.0
 ip nat inside
 ip access-group VISITORS-IN in
!
interface GigabitEthernet0/0/1.630
 encapsulation dot1Q 630
 ip address 172.28.63.1 255.255.255.248
 ip nat inside
!
interface GigabitEthernet0/0/1.690
 encapsulation dot1Q 690
 ip address 172.28.69.1 255.255.255.240
 ip access-group OFFICE-ONLY out
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
!
access-list 1 permit 172.28.61.0 0.0.0.63
access-list 1 permit 172.28.62.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
ip nat inside source static 172.28.63.2 203.0.113.3
!
access-list 5 permit host 172.28.61.10
!
ip access-list standard OFFICE-ONLY
 10 permit 172.28.61.0 0.0.0.63
 20 deny any
!
ip access-list extended VISITORS-IN
 10 permit tcp 172.28.62.0 0.0.0.255 host 172.28.63.2 eq www
 20 permit icmp 172.28.62.0 0.0.0.255 host 172.28.62.1 echo
 30 deny ip 172.28.62.0 0.0.0.255 172.28.0.0 0.0.255.255
 40 permit ip 172.28.62.0 0.0.0.255 any
!
ip access-list extended INTERNET-IN
 10 permit tcp any host 203.0.113.3 eq www
 20 permit tcp any host 203.0.113.2 established
 30 permit icmp any host 203.0.113.2 echo-reply
 40 deny ip any any
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

```
hostname SW-GALLERY
!
enable secret Example-Enable-1
username tech privilege 15 secret Example-Tech-1
ip domain-name pervinca.example
!
vlan 610
 name OFFICE
vlan 620
 name VISITORS
vlan 630
 name CATALOG
vlan 690
 name MGMT
vlan 900
 name NATIVE
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 610
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 620
!
interface FastEthernet0/21
 switchport mode access
 switchport access vlan 630
!
interface GigabitEthernet0/1
 description Trunk to R-GALLERY G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 610,620,630,690,900
 switchport mode trunk
!
interface Vlan690
 ip address 172.28.69.2 255.255.255.240
 no shutdown
!
ip default-gateway 172.28.69.1
!
access-list 5 permit host 172.28.61.10
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

**Why it is done this way.**

- **`INTERNET-IN` names `203.0.113.3`**, not `172.28.63.2`. For traffic coming in from outside, the inbound ACL works **before** the translation: the packet still has the public address.
- **`VISITORS-IN`, the order.** The two narrow permits come before the broad deny. Entry 30 covers `172.28.0.0`–`172.28.255.255` in one go, so it covers all the internal networks, including any you add later in that range.
- **`OFFICE-ONLY` is outbound** on `.690`: a standard ACL looks only at the source, so it goes close to the destination. Entry 20 repeats the implicit `deny`, to give you a counter.
- **A side effect.** A ping from PC-OFFICE to PC-VISIT leaves and arrives, but the reply enters through `.620` and hits entry 30: from the office, the visitors' PC looks as if it were off. This is acceptable, as long as you know about it.
- **What is missing.** The tasks do not mention **UDP** replies (DNS, for example): with an external DNS server you would need an entry like the one in [56.7](../lezioni/L56_acl_estese.md#l56_7). SRV-ARTWORKS has a similar limit: it replies to whoever contacts it, but it cannot open connections to the Internet: the replies would come back to `203.0.113.3` on a port other than 80. If it needs updates, add `permit tcp any host 203.0.113.3 established`.
- From inside, the catalog opens with the **private** address. With this configuration, `http://203.0.113.3` from PC-OFFICE usually does not work: NAT works between inside and outside.

**In Packet Tracer**, according to its help pages, `access-class` is accepted on the switch too, and the router accepts `established` and `echo-reply`. If it rejects them inside the named ACL, rewrite `INTERNET-IN` as a numbered ACL, for example `access-list 110 …`: the entries and their order do not change. The counters appear as `(9 match(es))`.

</details>

### Common mistakes

| Symptom | Likely cause | Reread |
| --- | --- | --- |
| Just one VLAN cannot reach the Internet | `ip nat inside` is missing, or the network is not in ACL 1 | [45.8](../lezioni/L45_nat.md#l45_8) |
| The catalog does not open from the Internet | `INTERNET-IN` names the private address | [56.7](../lezioni/L56_acl_estese.md#l56_7) |
| The office loses Internet access after `INTERNET-IN` | the replies are not permitted: `established` | [56.7](../lezioni/L56_acl_estese.md#l56_7) |
| The visitors cannot open the catalog | the broad deny comes before the permit | [55.2](../lezioni/L55_acl_standard.md#l55_2) |
| Nobody can reach management, not even the office | ACL applied inbound instead of outbound | [55.5](../lezioni/L55_acl_standard.md#l55_5) |
| You have locked yourself out of SSH | `access-class` with the wrong host: log in from the console | [55.8](../lezioni/L55_acl_standard.md#l55_8) |

---
<a id="f_7"></a>

## F.7 Contrappunto Music School: eight faults

*User reports only · ●●●●○ · about 2 hours · lessons L26–L45, L55–L56, L65 · suggested file: `F7_contrappunto_guasti.pkt`*

**Goal.** Find and fix eight faults in a network that is already configured, starting from what people say and not from the configuration.

**Scenario.** The Contrappunto Music School has two wings of classrooms in the same building and an auditorium across the street. Whoever configured the network left behind an addressing plan, which is correct, and a configuration that contains **eight errors**, all of them in the configuration: the cables, ports, and devices are fine. On Monday morning the school secretary forwards you the messages.

<a id="t-f07-01"></a>
**Table F.16 · T-F07-01** · links

| From | Port | To | Port |
| --- | --- | --- | --- |
| R-MUSIC | G0/0/0 | PROVIDER | G0/0/0 |
| R-MUSIC | G0/0/1 | SW-CLASSROOMS1 | Fa0/24 |
| R-MUSIC | G0/0/2 | R-HALL | G0/0/0 |
| SW-CLASSROOMS1 | Gi0/1 | SW-CLASSROOMS2 | Gi0/1 |
| SW-CLASSROOMS1 | Gi0/2 | SW-CLASSROOMS2 | Gi0/2 |
| PC-HALL | Fa0 | R-HALL | G0/0/1 |
| PC-STUDENT1 | Fa0 | SW-CLASSROOMS1 | Fa0/1 |
| PC-TEACHER1 | Fa0 | SW-CLASSROOMS1 | Fa0/11 |
| SRV-SCORES | Fa0 | SW-CLASSROOMS1 | Fa0/12 |
| PC-STUDENT2 | Fa0 | SW-CLASSROOMS2 | Fa0/1 |
| PC-TEACHER2 | Fa0 | SW-CLASSROOMS2 | Fa0/11 |
| SRV-EXTERNAL | Fa0 | PROVIDER | G0/0/1 |

The G0/0/2 port of R-MUSIC needs the GLC-T module.

<a id="f-f07-01"></a>
**Figure F.7**

![R-MUSIC connected to the provider, to R-HALL, and to the switch SW-CLASSROOMS1. Two cables join SW-CLASSROOMS1 and SW-CLASSROOMS2. Each switch has a student PC in VLAN 710 and a teacher PC in VLAN 720; the server SRV-SCORES is in VLAN 720.](../figure/F/F-F07-01.svg)

The school's network as it should be. The eight faults are not marked: you will mark them yourself.

<a id="t-f07-02"></a>
**Table F.17 · T-F07-02** · the plan, **correct**

| Device | Interface | VLAN | Address | Gateway |
| --- | --- | --- | --- | --- |
| R-MUSIC | G0/0/1.710 | 710 STUDENTS | `10.77.10.1/24` | — |
| R-MUSIC | G0/0/1.720 | 720 TEACHERS | `10.77.20.1/25` | — |
| R-MUSIC | G0/0/1.790 | 790 MGMT | `10.77.90.1/28` | — |
| R-MUSIC | G0/0/2 | — | `10.77.255.1/30` | — |
| R-MUSIC | G0/0/0 | — | `198.51.100.42/30` | — |
| R-HALL | G0/0/0 | — | `10.77.255.2/30` | — |
| R-HALL | G0/0/1 | — | `10.77.50.1/26` | — |
| SW-CLASSROOMS1 | Vlan790 | 790 MGMT | `10.77.90.2/28` | `10.77.90.1` |
| SW-CLASSROOMS2 | Vlan790 | 790 MGMT | `10.77.90.3/28` | `10.77.90.1` |
| SRV-SCORES | Fa0 | 720 TEACHERS | `10.77.20.10/25` | `10.77.20.1` |
| PC-HALL | Fa0 | — | `10.77.50.10/26` | `10.77.50.1` |
| PC-STUDENT1 | Fa0 | 710 STUDENTS | DHCP | DHCP |
| PC-STUDENT2 | Fa0 | 710 STUDENTS | DHCP | DHCP |
| PC-TEACHER1 | Fa0 | 720 TEACHERS | DHCP | DHCP |
| PC-TEACHER2 | Fa0 | 720 TEACHERS | DHCP | DHCP |
| PROVIDER | G0/0/0 | — | `198.51.100.41/30` | — |
| PROVIDER | G0/0/1 | — | `203.0.113.89/29` | — |
| SRV-EXTERNAL | Fa0 | — | `203.0.113.90/29` | `203.0.113.89` |

**How it should work.** On both switches, ports Fa0/1–10 are for students and Fa0/11–20 for teachers. Between the switches there is an LACP EtherChannel with two cables. Everyone reaches the Internet through PAT on R-MUSIC. The auditorium is connected with OSPF in area 0, and it also learns the default route that way. On the teachers' network, students can see only the web page on SRV-SCORES.

### The configuration, with the faults in it

Paste it exactly as it is, one device at a time. PC-HALL and the two servers have the fixed addresses in Table F.17; the four classroom PCs use DHCP. SRV-SCORES and SRV-EXTERNAL have the HTTP service turned on.

```
hostname PROVIDER
!
interface GigabitEthernet0/0/0
 ip address 198.51.100.41 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 203.0.113.89 255.255.255.248
 no shutdown
```

```
hostname R-MUSIC
!
ip dhcp excluded-address 10.77.10.1 10.77.10.29
ip dhcp excluded-address 10.77.20.1 10.77.20.69
!
ip dhcp pool STUDENTS
 network 10.77.10.0 255.255.255.0
 default-router 10.77.10.254
!
ip dhcp pool TEACHERS
 network 10.77.20.0 255.255.255.128
 default-router 10.77.20.1
!
interface GigabitEthernet0/0/0
 description To PROVIDER
 ip address 198.51.100.42 255.255.255.252
 ip nat outside
 no shutdown
!
interface GigabitEthernet0/0/1
 description Trunk to SW-CLASSROOMS1 Fa0/24
 no shutdown
!
interface GigabitEthernet0/0/1.710
 encapsulation dot1Q 710
 ip address 10.77.10.1 255.255.255.0
 ip nat inside
 ip access-group STUDENTS-IN in
!
interface GigabitEthernet0/0/1.720
 encapsulation dot1Q 720
 ip address 10.77.20.1 255.255.255.128
 ip nat inside
!
interface GigabitEthernet0/0/1.790
 encapsulation dot1Q 790
 ip address 10.77.90.1 255.255.255.240
!
interface GigabitEthernet0/0/2
 description To R-HALL G0/0/0
 ip address 10.77.255.1 255.255.255.252
 ip nat inside
 no shutdown
!
router ospf 1
 router-id 10.77.255.101
 passive-interface GigabitEthernet0/0/1.710
 passive-interface GigabitEthernet0/0/1.720
 passive-interface GigabitEthernet0/0/1.790
 network 10.77.10.0 0.0.0.255 area 0
 network 10.77.20.0 0.0.0.127 area 0
 network 10.77.90.0 0.0.0.15 area 0
 network 10.77.255.0 0.0.0.3 area 0
!
ip route 0.0.0.0 0.0.0.0 198.51.100.41
!
access-list 1 permit 10.77.10.0 0.0.0.255
access-list 1 permit 10.77.20.0 0.0.0.63
access-list 1 permit 10.77.50.0 0.0.0.63
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
!
ip access-list extended STUDENTS-IN
 10 deny ip 10.77.10.0 0.0.0.255 10.77.20.0 0.0.0.127
 20 permit tcp 10.77.10.0 0.0.0.255 host 10.77.20.10 eq www
 30 permit ip any any
```

```
hostname R-HALL
!
interface GigabitEthernet0/0/0
 description To R-MUSIC G0/0/2
 ip address 10.77.255.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/0/1
 description Auditorium LAN
 ip address 10.77.50.1 255.255.255.192
 no shutdown
!
router ospf 1
 router-id 10.77.255.102
 passive-interface GigabitEthernet0/0/1
 network 10.77.50.0 0.0.0.63 area 0
 network 10.77.255.0 0.0.0.3 area 1
```

```
hostname SW-CLASSROOMS1
!
spanning-tree mode rapid-pvst
spanning-tree vlan 710,720,790,900 priority 24576
!
vlan 710
 name STUDENTS
vlan 720
 name TEACHERS
vlan 790
 name MGMT
vlan 900
 name NATIVE
!
interface Port-channel1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,790,900
 switchport mode trunk
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 710
 spanning-tree portfast
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 720
 spanning-tree portfast
!
interface FastEthernet0/24
 description Trunk to R-MUSIC G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,790,900
 switchport mode trunk
!
interface GigabitEthernet0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,790,900
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet0/2
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,790,900
 switchport mode trunk
 channel-group 1 mode active
!
interface Vlan790
 ip address 10.77.90.2 255.255.255.240
 no shutdown
!
ip default-gateway 10.77.90.1
```

```
hostname SW-CLASSROOMS2
!
spanning-tree mode rapid-pvst
!
vlan 710
 name STUDENTS
vlan 720
 name TEACHERS
vlan 790
 name MGMT
vlan 900
 name NATIVE
!
interface Port-channel1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,900
 switchport mode trunk
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 710
 spanning-tree portfast
!
interface FastEthernet0/11
 switchport mode access
 switchport access vlan 702
 spanning-tree portfast
!
interface range FastEthernet0/12 - 20
 switchport mode access
 switchport access vlan 720
 spanning-tree portfast
!
interface GigabitEthernet0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,900
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet0/2
 switchport trunk native vlan 900
 switchport trunk allowed vlan 710,720,900
 switchport mode trunk
 channel-group 1 mode active
 shutdown
!
interface Vlan790
 ip address 10.77.90.3 255.255.255.240
 no shutdown
!
ip default-gateway 10.77.90.1
```

### The reports

1. *A teacher in wing 2 (PC-TEACHER2):* “My computer says there's no network. The student's computer, in the room next door, at least has an address.”
2. *The janitor:* “On Saturday, while cleaning, I unplugged the first of the two cables between the cabinets. They had told me the other one was enough, but wing 2 stopped working.”
3. *The person who looks after the switches:* “From the router I can reach `10.77.90.2`, but `10.77.90.3` doesn't reply.”
4. *The students in both wings:* “We're connected, we can see each other, but nothing opens.”
5. *A teacher (PC-TEACHER1):* “I can open the scores on the server, but not the Internet.”
6. *The auditorium (PC-HALL):* “We're cut off: we can't reach the school, and the Internet doesn't work.”

Six reports, eight faults: two are hidden behind others, and you will see them only after you have fixed the first ones.

### Tasks

For each fault, write one line: **symptom, hypothesis, command that confirms it, fix, check**. Fix one thing at a time and, after each fix, repeat the test that was failing. Do not start from `show running-config`: begin with the `show` commands for the layer you suspect ([65.4](../lezioni/L65_troubleshooting.md#l65_4)).

### Checks

When you have finished, all these tests succeed except the last one:

| No. | From | To | Expected result |
| --- | --- | --- | --- |
| 1 | PC-TEACHER2 | *IP Configuration*, DHCP | an address of `10.77.20.70` or higher |
| 2 | R-MUSIC | `ping 10.77.90.3` | replies |
| 3 | PC-STUDENT1 | `http://203.0.113.90` | opens |
| 4 | PC-STUDENT2 | `http://10.77.20.10` | opens |
| 5 | PC-TEACHER1 | `http://203.0.113.90` | opens |
| 6 | PC-HALL | `http://10.77.20.10` | opens |
| 7 | PC-HALL | `http://203.0.113.90` | opens |
| 8 | PC-STUDENT1 | `ping 10.77.20.10` | **blocked**, as it should be |

And the channel between the switches has two `(P)` ports:

```
SW-CLASSROOMS2# show etherchannel summary
…
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(P)
```

<details>
<summary>Hint: where to start for each report</summary>

| Report | First command |
| --- | --- |
| 1 | `show vlan brief` on SW-CLASSROOMS2 |
| 2 | `show etherchannel summary`, then `show ip interface brief`, on both switches |
| 3 | `show ip interface brief` on SW-CLASSROOMS2, then `show interfaces trunk` |
| 4 | `ipconfig` on the PC, then compare with the plan |
| 5 | `show ip nat translations` on R-MUSIC while the teacher tries |
| 6 | `show ip ospf neighbor` on R-HALL |

</details>

<details>
<summary>Solution, fault by fault</summary>

**Fault 1 · the VLAN with swapped digits** (report 1)

- **Symptom:** PC-TEACHER2 has a `169.254.x.x` address.
- **What reveals it:** `show vlan brief` on SW-CLASSROOMS2. VLAN 720 does not have Fa0/11, which is in a VLAN 702 that nobody wanted:

  ```
  702  VLAN0702                         active    Fa0/11
  720  TEACHERS                         active    Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                  Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                  Fa0/20
  ```

- **Fix:**

  ```
  ! on SW-CLASSROOMS2
  interface FastEthernet0/11
   switchport access vlan 720
  no vlan 702
  ```

- **Reread** [27.5](../lezioni/L27_vlan.md#l27_5).

**Fault 2 · the port left shut down** (report 2)

- **Symptom:** the “double” link works on just one cable, the first; without it, wing 2 is cut off.
- **What reveals it:** `show etherchannel summary`, which is the same on both switches:

  ```
  1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(D)
  ```

  The `D` means down: the channel is running on a single member and, as long as that one holds, nobody notices. To find out **which side** the error is on, compare `show ip interface brief`: on SW-CLASSROOMS1, Gi0/2 is `down` (it hears nobody on the other side); on SW-CLASSROOMS2 it is `administratively down`, that is, turned off with `shutdown`.
- **Fix:**

  ```
  ! on SW-CLASSROOMS2
  interface GigabitEthernet0/2
   no shutdown
  ```

- **Check:** two `(P)` ports in the channel. Then unplug the first cable: wing 2 keeps working. Plug it back in.
- **Reread** [26.3](../lezioni/L26_interfacce.md#l26_3) and [32.5](../lezioni/L32_etherchannel.md#l32_5).

**Fault 3 · the management VLAN that does not get through** (report 3)

- **Symptom:** SW-CLASSROOMS2 works, but you cannot reach it.
- **What reveals it:** `show ip interface brief` on SW-CLASSROOMS2, where `Vlan790` is `up` but its protocol is `down`, and `show interfaces trunk`: 790 is missing from the VLANs allowed on Po1. No interface carries VLAN 790, so the SVI stays down. On SW-CLASSROOMS1, however, 790 is allowed: if you look at only one side, you will not notice.
- **Fix**, on the channel, not on the individual members:

  ```
  ! on SW-CLASSROOMS2
  interface Port-channel1
   switchport trunk allowed vlan add 790
  ```

  Use `show running-config` to check that the change has also reached the two Gi ports; if not, repeat it there, otherwise the members no longer match the channel.
- **Reread** [28.7](../lezioni/L28_trunk.md#l28_7) and [36.7](../lezioni/L36_inter_vlan.md#l36_7).

**Fault 4 · a gateway that does not exist** (report 4)

- **Symptom:** the students have a correct address and can see each other, but they cannot get out of their network.
- **What reveals it:** `ipconfig` on PC-STUDENT1: `Default Gateway: 10.77.10.254`. The plan says `.1`. The wrong gateway comes from the DHCP pool.
- **Fix:**

  ```
  ! on R-MUSIC
  ip dhcp pool STUDENTS
   default-router 10.77.10.1
  ```

  Then the PCs must request their address again: they are still using the old settings. If `show running-config` shows two gateways, remove the old one with `no default-router 10.77.10.254` and enter the right one again.
- **Reread** [43.6](../lezioni/L43_dhcpv4.md#l43_6).

**Fault 5 · the entry that is never reached** (hidden behind 4)

- **Symptom:** the students can now use the Internet, but `http://10.77.20.10` does not open.
- **What reveals it:** `show access-lists STUDENTS-IN`: the counter for entry 10 grows with every attempt, while the one for entry 20 stays at zero. The deny for the whole teachers' network comes **before** the permit for the server.
- **Fix:**

  ```
  ! on R-MUSIC
  ip access-list extended STUDENTS-IN
   no 20
   5 permit tcp 10.77.10.0 0.0.0.255 host 10.77.20.10 eq www
  ```

- **Reread** [55.2](../lezioni/L55_acl_standard.md#l55_2) and [56.6](../lezioni/L56_acl_estese.md#l56_6).

**Fault 6 · half a network without NAT** (report 5)

- **Symptom:** the teachers' PCs open the scores on the internal server, but they cannot use the Internet. Try from the browser on SRV-SCORES (`.10`), on the same network: that one gets out. This is your clue.
- **What reveals it:** `show ip nat translations`: while PC-TEACHER1 (`10.77.20.70` or higher) tries, no line appears for it. `show access-lists 1` shows `permit 10.77.20.0, wildcard bits 0.0.0.63`, which stops at `.63`. The network is a /25: the correct wildcard mask is `0.0.0.127`.
- **Fix:**

  ```
  ! on R-MUSIC
  ip access-list standard 1
   no 20
   20 permit 10.77.20.0 0.0.0.127
  ```

  If your version does not let you edit single entries, delete ACL 1 and write the three entries again.
- **Reread** [45.8](../lezioni/L45_nat.md#l45_8) and [55.3](../lezioni/L55_acl_standard.md#l55_3).

**Fault 7 · two areas on the same cable** (report 6)

- **Symptom:** the auditorium is cut off, but from R-HALL `ping 10.77.255.1` gets replies: the cable and the addresses are correct.
- **What reveals it:** `show ip ospf neighbor`, which is empty, and then `show ip ospf interface G0/0/0` on R-HALL: `Area 1`. On R-MUSIC, G0/0/2 is in area 0. The Hellos are dropped.
- **Fix:**

  ```
  ! on R-HALL
  router ospf 1
   no network 10.77.255.0 0.0.0.3 area 1
   network 10.77.255.0 0.0.0.3 area 0
  ```

- **Reread** [40.6](../lezioni/L40_ospf_reti.md#l40_6).

**Fault 8 · the default route that is never advertised** (hidden behind 7)

- **Symptom:** the auditorium can now open the scores, but not the Internet.
- **What reveals it:** `show ip route` on R-HALL: the school's `O` routes are there, but you see `Gateway of last resort is not set` and no `O*E2`. R-MUSIC has the default route, but it does not tell anyone.
- **Fix:**

  ```
  ! on R-MUSIC
  router ospf 1
   default-information originate
  ```

- **Check:**

  ```
  R-HALL# show ip route ospf
  …
  Gateway of last resort is 10.77.255.1 to network 0.0.0.0

  O*E2  0.0.0.0/0 [110/1] via 10.77.255.1, 00:00:21, GigabitEthernet0/0/0
        10.0.0.0/8 is variably subnetted, 7 subnets, 6 masks
  O        10.77.10.0/24 [110/2] via 10.77.255.1, 00:04:02, GigabitEthernet0/0/0
  O        10.77.20.0/25 [110/2] via 10.77.255.1, 00:04:02, GigabitEthernet0/0/0
  O        10.77.90.0/28 [110/2] via 10.77.255.1, 00:04:02, GigabitEthernet0/0/0
  ```

- **Reread** [39.7](../lezioni/L39_ospf.md#l39_7).

**In Packet Tracer.** Fault 1 creates VLAN 702 automatically, with a message. If you paste the configuration of SW-CLASSROOMS2 before the one for SW-CLASSROOMS1, wait a minute before you look at the channel.

</details>

### Common troubleshooting mistakes

| Mistake | Why it costs time | Reread |
| --- | --- | --- |
| Fixing two things at once | you do not know which of the two worked | [65.2](../lezioni/L65_troubleshooting.md#l65_2) |
| Stopping at the first fix | two faults are hidden behind others: repeat the test after every fix | [65.2](../lezioni/L65_troubleshooting.md#l65_2) |
| Reading the configuration from start to finish | with five devices, the right command is faster | [65.3](../lezioni/L65_troubleshooting.md#l65_3) |
| Looking at only one side of a link | trunks, channels, and OSPF depend on both sides | [65.4](../lezioni/L65_troubleshooting.md#l65_4) |

---

<a id="f_8"></a>

## F.8 Punta Grecale Aquarium: the final test

*No help · ●●●●● · 3–4 hours, in two sessions if you like · lessons L17, L24–L45, L55–L58, L67 · suggested file: `F8_grecale.pkt`*

**Goal.** Design, configure, and test a two-site network on your own. There are no hints here: you get the requirements, the scoring grid and, at the end, **one** possible solution.

**Scenario.** The Punta Grecale Aquarium has a main site with the tanks and the laboratories, and a ticket office at the harbor with a room for the public. A Gigabit link joins the two sites. The Internet connection comes in at the main site. A server shows live images of the tanks: visitors watch them in the public room, and anyone can watch them from the Internet.

<a id="t-f08-01"></a>
**Table F.18 · T-F08-01** · links

| From | Port | To | Port |
| --- | --- | --- | --- |
| R-AQUARIUM | G0/0/0 | PROVIDER | G0/0/0 |
| R-AQUARIUM | G0/0/1 | SW-TANKS1 | Fa0/24 |
| R-AQUARIUM | G0/0/2 | R-HARBOR | G0/0/0 |
| SW-TANKS1 | Gi0/1 | SW-TANKS2 | Gi0/1 |
| SW-TANKS1 | Gi0/2 | SW-TANKS2 | Gi0/2 |
| R-HARBOR | G0/0/1 | SW-HARBOR | Gi0/1 |
| PC-RESEARCH1 | Fa0 | SW-TANKS1 | Fa0/1 |
| PC-MGMT | Fa0 | SW-TANKS1 | Fa0/21 |
| PC-RESEARCH2 | Fa0 | SW-TANKS2 | Fa0/1 |
| SRV-IMAGES | Fa0 | SW-TANKS2 | Fa0/11 |
| PC-PUBLIC | Fa0 | SW-HARBOR | Fa0/1 |
| PC-TICKETS | Fa0 | SW-HARBOR | Fa0/11 |
| SRV-EXTERNAL | Fa0 | PROVIDER | G0/0/1 |

Port G0/0/2 on R-AQUARIUM needs the GLC-T module.

<a id="f-f08-01"></a>
**Figure F.8**

![Two sites connected to each other. At the main site there are a router, two switches joined by two cables, two research PCs, a management PC, and a server; at the harbor there are a router, a switch, a PC for the public, and one for the ticket office. The router at the main site is connected to the provider.](../figure/F/F-F08-01.svg)

The two sites of the Punta Grecale Aquarium. You decide the addresses.

### Requirements

**R1 · Addresses (12 points).** Take everything from `172.19.96.0/22`, using variable-length masks, starting with the largest network and leaving no gaps. The gateway is the first address of each network and must be **added** to the devices listed.

| Network | VLAN | Site | Devices |
| --- | --- | --- | --- |
| PUBLIC | 830 | harbor | 200 |
| RESEARCH | 810 | aquarium | 100 |
| TANKS (sensors and server) | 820 | aquarium | 25 |
| MGMT | 890 | aquarium | 10 |
| TICKETS | 840 | harbor | 12, including the harbor switch |
| link between the routers | — | — | 2 routers |

**R2 · Switches (14 points).** Fa0/1–10 go in the first VLAN of each site and Fa0/11–20 in the second (aquarium: 810 and 820; harbor: 830 and 840); at the main site, Fa0/21 on SW-TANKS1 goes in VLAN 890. Trunks use native VLAN 900 and carry only the VLANs they need. An LACP EtherChannel joins the two switches at the main site. Unused ports are shut down, in VLAN 901. Use Rapid PVST+, with SW-TANKS1 as root for all the VLANs at the main site, and PortFast and BPDU Guard on the ports of the end devices.

**R3 · Inter-VLAN routing and DHCP (14 points).** Router-on-a-stick at both sites. R-AQUARIUM hands out addresses for **both** sites, to RESEARCH, PUBLIC, and TICKETS. Keep the first 9 addresses of RESEARCH and of PUBLIC and the first 5 of TICKETS free for static addresses, gateway included. SRV-IMAGES, PC-MGMT, and the switches have static addresses.

**R4 · OSPFv2 (12 points).** Area 0 between the two routers. R-AQUARIUM is the DR on the link. No Hellos toward the LANs. The harbor receives its default route from OSPF, with no static routes. The provider's network is not advertised in OSPF.

**R5 · IPv6 (10 points).** Prefix `2001:db8:5e11::/48`. RESEARCH, TICKETS, and the link between the routers are dual stack, with OSPFv3 in area 0. The PCs on the two networks can reach each other over IPv6. There is no IPv6 Internet access.

**R6 · NAT (12 points).** The provider is `198.51.100.65/29`; R-AQUARIUM has `.66`. RESEARCH, PUBLIC, and TICKETS access the Internet using this R-AQUARIUM address. SRV-IMAGES can be reached from the Internet at `http://198.51.100.67`. MGMT and the sensors in TANKS have no Internet access.

**R7 · Filters (14 points).** The public can open `http://` on SRV-IMAGES, at its internal address, and can access the Internet; no other internal destination is allowed. DHCP must keep working. SSH is enabled on all the routers and switches, only from the MGMT network: from the other networks it is refused over both IPv4 and IPv6.

**R8 · Defenses at the harbor (6 points).** On SW-HARBOR: DHCP snooping for PUBLIC and TICKETS; on the port of PC-TICKETS, a single MAC address, learned and written into the configuration, and if there is a violation the port drops the offending frames and counts them, without shutting down. Do this requirement **last**, after testing everything else: for snooping, you score the **configuration**, not the address the PCs receive.

**R9 · Saving and documentation (6 points).** Configurations saved; one page with the addressing plan, the ports, and the links.

**Already done for you: the provider.** The external server is `203.0.113.70/28`, gateway `203.0.113.65`, with HTTP turned on.

```
hostname PROVIDER
!
interface GigabitEthernet0/0/0
 ip address 198.51.100.65 255.255.255.248
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 203.0.113.65 255.255.255.240
 no shutdown
```

### Acceptance testing

The results do not depend on the addresses you chose. One line of the grid must be checked **before** you apply the filters of R7: that all the VLANs can reach each other. Run those pings when you have finished R4, and write down the result. Do tests 1 to 11 **before** you turn on the snooping of R8; afterward, check snooping with `show ip dhcp snooping` and do test 12. Before you swap the PCs, run a ping from PC-TICKETS: the switch learns its MAC address only when it receives a frame. At the end, save everything again.

<a id="t-f08-02"></a>
**Table F.19 · T-F08-02** · the final tests

| No. | Test | Expected result |
| --- | --- | --- |
| 1 | PC-RESEARCH1, PC-RESEARCH2, PC-PUBLIC, PC-TICKETS using DHCP | each one receives an address on its own network |
| 2 | PC-RESEARCH1 → ping PC-TICKETS, IPv4 and IPv6 | replies |
| 3 | PC-RESEARCH2, PC-PUBLIC, and PC-TICKETS → `http://203.0.113.70` | opens |
| 4 | SRV-EXTERNAL → `http://198.51.100.67` | opens |
| 5 | PC-PUBLIC → `http://` on SRV-IMAGES, internal address | opens |
| 6 | PC-PUBLIC → ping SRV-IMAGES, PC-RESEARCH1, and PC-TICKETS | blocked |
| 7 | PC-MGMT → SSH to the two routers and the three switches | logs in |
| 8 | PC-RESEARCH1 and PC-TICKETS → SSH to the same devices, and to the two routers over IPv6 too | refused |
| 9 | PC-MGMT → `ping 203.0.113.70` | no reply |
| 10 | unplug one cable of the EtherChannel: PC-RESEARCH1 → PC-RESEARCH2 | replies, with one lost ping at most |
| 11 | `show ip ospf neighbor` on R-HARBOR | one neighbor, `FULL/DR` |
| 12 | connect another PC in place of PC-TICKETS (put the right one back at the end) | it cannot communicate, the port stays up |

### Self-assessment grid

Give yourself the points for a line **only** if you have checked it, not if “it should work”.

<a id="t-f08-03"></a>
**Table F.20 · T-F08-03** · 100 points

| Requirement | What you check | Points |
| --- | --- | --- |
| R1 | correct prefixes for all six networks | 6 |
| R1 | no overlaps, no gaps, gateway at the first address | 6 |
| R2 | VLANs, ports, and trunks with only the VLANs they need | 5 |
| R2 | `Po1(SU)` with two `(P)`; test 10 passed | 4 |
| R2 | SW-TANKS1 is root; PortFast and BPDU Guard | 3 |
| R2 | unused ports shut down and parked | 2 |
| R3 | all the VLANs can reach each other (before the ACLs) | 5 |
| R3 | DHCP at the main site, with the exclusions | 4 |
| R3 | DHCP at the harbor through the relay | 5 |
| R4 | FULL adjacency and `O` routes on both sides | 5 |
| R4 | R-AQUARIUM is DR, passive interfaces | 3 |
| R4 | `O*E2` on R-HARBOR | 4 |
| R5 | IPv6 addresses and `ipv6 unicast-routing` | 4 |
| R5 | OSPFv3 adjacency and test 2 over IPv6 | 6 |
| R6 | PAT for the three networks (test 3), and only for those (test 9 and `show access-lists`) | 7 |
| R6 | static NAT, test 4 | 5 |
| R7 | tests 5 and 6, with DHCP for the public still working | 9 |
| R7 | SSH only from the MGMT network, on **all** the devices: tests 7 and 8 | 5 |
| R8 | snooping, from the configuration: VLANs 830 and 840, only the port toward the router trusted | 3 |
| R8 | port security, test 12 | 3 |
| R9 | configurations saved (`show startup-config` on every device) and documentation page complete | 6 |
| | **Total** | **100** |

**How to read your score.**

- **85–100:** you can build a network of this size on your own. Redo only the parts where you lost points.
- **65–84:** you have the basics. See which requirements cost you the most points and redo the lab on each of those topics (you will find them in F.1 to F.6).
- **below 65:** this is not a failing grade, it is a map. Reread the lessons for the requirements you missed and try again in a week, with a new file.

<details>
<summary>One possible solution · the addressing plan</summary>

| Network | Devices + gateway | Prefix | Assigned network | Gateway | Broadcast |
| --- | --- | --- | --- | --- | --- |
| PUBLIC | 201 | /24 (254 hosts) | `172.19.96.0/24` | `172.19.96.1` | `172.19.96.255` |
| RESEARCH | 101 | /25 (126 hosts) | `172.19.97.0/25` | `172.19.97.1` | `172.19.97.127` |
| TANKS | 26 | /27 (30 hosts) | `172.19.97.128/27` | `172.19.97.129` | `172.19.97.159` |
| TICKETS | 13 | /28 (14 hosts) | `172.19.97.160/28` | `172.19.97.161` | `172.19.97.175` |
| MGMT | 11 | /28 (14 hosts) | `172.19.97.176/28` | `172.19.97.177` | `172.19.97.191` |
| link | 2 | /30 (2 hosts) | `172.19.97.192/30` | — | `172.19.97.195` |

The range from `172.19.97.196` to `172.19.99.255` stays free. On the link, R-AQUARIUM is `.193` and R-HARBOR is `.194`. TICKETS and MGMT have the same prefix: swapping them is just as correct.

<a id="t-f08-04"></a>
**Table F.21 · T-F08-04** · addresses in the solution

| Device | Interface | VLAN | Address | Gateway |
| --- | --- | --- | --- | --- |
| R-AQUARIUM | G0/0/0 | — | `198.51.100.66/29` | — |
| R-AQUARIUM | G0/0/1.810 | 810 RESEARCH | `172.19.97.1/25` | — |
| R-AQUARIUM | G0/0/1.820 | 820 TANKS | `172.19.97.129/27` | — |
| R-AQUARIUM | G0/0/1.890 | 890 MGMT | `172.19.97.177/28` | — |
| R-AQUARIUM | G0/0/2 | — | `172.19.97.193/30` | — |
| R-HARBOR | G0/0/0 | — | `172.19.97.194/30` | — |
| R-HARBOR | G0/0/1.830 | 830 PUBLIC | `172.19.96.1/24` | — |
| R-HARBOR | G0/0/1.840 | 840 TICKETS | `172.19.97.161/28` | — |
| SW-TANKS1 | Vlan890 | 890 MGMT | `172.19.97.178/28` | `172.19.97.177` |
| SW-TANKS2 | Vlan890 | 890 MGMT | `172.19.97.179/28` | `172.19.97.177` |
| SW-HARBOR | Vlan840 | 840 TICKETS | `172.19.97.162/28` | `172.19.97.161` |
| SRV-IMAGES | Fa0 | 820 TANKS | `172.19.97.130/27` | `172.19.97.129` |
| PC-MGMT | Fa0 | 890 MGMT | `172.19.97.180/28` | `172.19.97.177` |
| PC-RESEARCH1 | Fa0 | 810 RESEARCH | DHCP | DHCP |
| PC-RESEARCH2 | Fa0 | 810 RESEARCH | DHCP | DHCP |
| PC-PUBLIC | Fa0 | 830 PUBLIC | DHCP | DHCP |
| PC-TICKETS | Fa0 | 840 TICKETS | DHCP | DHCP |
| PROVIDER | G0/0/0 | — | `198.51.100.65/29` | — |
| PROVIDER | G0/0/1 | — | `203.0.113.65/28` | — |
| SRV-EXTERNAL | Fa0 | — | `203.0.113.70/28` | `203.0.113.65` |

</details>

<details>
<summary>One possible solution · the routers</summary>

```
hostname R-AQUARIUM
!
enable secret Example-Enable-1
username tech privilege 15 secret Example-Tech-1
ip domain-name grecale.example
ipv6 unicast-routing
!
ip dhcp excluded-address 172.19.97.1 172.19.97.9
ip dhcp excluded-address 172.19.96.1 172.19.96.9
ip dhcp excluded-address 172.19.97.161 172.19.97.165
!
ip dhcp pool RESEARCH
 network 172.19.97.0 255.255.255.128
 default-router 172.19.97.1
!
ip dhcp pool PUBLIC
 network 172.19.96.0 255.255.255.0
 default-router 172.19.96.1
!
ip dhcp pool TICKETS
 network 172.19.97.160 255.255.255.240
 default-router 172.19.97.161
!
interface GigabitEthernet0/0/0
 description Link to PROVIDER
 ip address 198.51.100.66 255.255.255.248
 ip nat outside
 no shutdown
!
interface GigabitEthernet0/0/1
 description Trunk to SW-TANKS1 Fa0/24
 no shutdown
!
interface GigabitEthernet0/0/1.810
 encapsulation dot1Q 810
 ip address 172.19.97.1 255.255.255.128
 ip nat inside
 ipv6 address 2001:db8:5e11:810::1/64
 ipv6 ospf 1 area 0
!
interface GigabitEthernet0/0/1.820
 encapsulation dot1Q 820
 ip address 172.19.97.129 255.255.255.224
 ip nat inside
!
interface GigabitEthernet0/0/1.890
 encapsulation dot1Q 890
 ip address 172.19.97.177 255.255.255.240
!
interface GigabitEthernet0/0/2
 description Link to R-HARBOR G0/0/0
 ip address 172.19.97.193 255.255.255.252
 ip nat inside
 ip ospf priority 200
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:5e11:ff::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 172.19.255.1
 passive-interface GigabitEthernet0/0/1.810
 passive-interface GigabitEthernet0/0/1.820
 passive-interface GigabitEthernet0/0/1.890
 network 172.19.97.0 0.0.0.127 area 0
 network 172.19.97.128 0.0.0.31 area 0
 network 172.19.97.176 0.0.0.15 area 0
 network 172.19.97.192 0.0.0.3 area 0
 default-information originate
!
ipv6 router ospf 1
 router-id 172.19.255.1
 passive-interface GigabitEthernet0/0/1.810
!
ip route 0.0.0.0 0.0.0.0 198.51.100.65
!
access-list 1 permit 172.19.97.0 0.0.0.127
access-list 1 permit 172.19.96.0 0.0.0.255
access-list 1 permit 172.19.97.160 0.0.0.15
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
ip nat inside source static 172.19.97.130 198.51.100.67
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
ipv6 access-list VTY-V6
 deny ipv6 any any
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 ipv6 access-class VTY-V6 in
 login local
 transport input ssh
```

```
hostname R-HARBOR
!
enable secret Example-Enable-1
username tech privilege 15 secret Example-Tech-1
ip domain-name grecale.example
ipv6 unicast-routing
!
interface GigabitEthernet0/0/0
 description Link to R-AQUARIUM G0/0/2
 ip address 172.19.97.194 255.255.255.252
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:5e11:ff::2/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/0/1
 description Trunk to SW-HARBOR Gi0/1
 no shutdown
!
interface GigabitEthernet0/0/1.830
 encapsulation dot1Q 830
 ip address 172.19.96.1 255.255.255.0
 ip helper-address 172.19.97.193
 ip access-group PUBLIC-IN in
!
interface GigabitEthernet0/0/1.840
 encapsulation dot1Q 840
 ip address 172.19.97.161 255.255.255.240
 ip helper-address 172.19.97.193
 ipv6 address 2001:db8:5e11:840::1/64
 ipv6 ospf 1 area 0
!
router ospf 1
 router-id 172.19.255.2
 passive-interface GigabitEthernet0/0/1.830
 passive-interface GigabitEthernet0/0/1.840
 network 172.19.96.0 0.0.0.255 area 0
 network 172.19.97.160 0.0.0.15 area 0
 network 172.19.97.192 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 172.19.255.2
 passive-interface GigabitEthernet0/0/1.840
!
ip access-list extended PUBLIC-IN
 10 permit udp any any eq bootps
 20 permit tcp 172.19.96.0 0.0.0.255 host 172.19.97.130 eq www
 30 deny ip 172.19.96.0 0.0.0.255 172.19.96.0 0.0.3.255
 40 permit ip 172.19.96.0 0.0.0.255 any
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
ipv6 access-list VTY-V6
 deny ipv6 any any
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 ipv6 access-class VTY-V6 in
 login local
 transport input ssh
```

</details>

<details>
<summary>One possible solution · the switches</summary>

```
hostname SW-TANKS1
!
enable secret Example-Enable-1
username tech privilege 15 secret Example-Tech-1
ip domain-name grecale.example
spanning-tree mode rapid-pvst
spanning-tree vlan 810,820,890,900 priority 24576
!
vlan 810
 name RESEARCH
vlan 820
 name TANKS
vlan 890
 name MGMT
vlan 900
 name NATIVE
vlan 901
 name PARKING
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 810
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 820
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/21
 switchport mode access
 switchport access vlan 890
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/22 - 23
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface FastEthernet0/24
 description Trunk to R-AQUARIUM G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 810,820,890,900
 switchport mode trunk
!
interface range GigabitEthernet0/1 - 2
 description Po1 to SW-TANKS2
 switchport trunk native vlan 900
 switchport trunk allowed vlan 810,820,890,900
 switchport mode trunk
 channel-group 1 mode active
!
interface Vlan890
 ip address 172.19.97.178 255.255.255.240
 no shutdown
!
ip default-gateway 172.19.97.177
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

```
hostname SW-TANKS2
!
enable secret Example-Enable-1
username tech privilege 15 secret Example-Tech-1
ip domain-name grecale.example
spanning-tree mode rapid-pvst
!
vlan 810
 name RESEARCH
vlan 820
 name TANKS
vlan 890
 name MGMT
vlan 900
 name NATIVE
vlan 901
 name PARKING
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 810
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 820
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/21 - 24
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface range GigabitEthernet0/1 - 2
 description Po1 to SW-TANKS1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 810,820,890,900
 switchport mode trunk
 channel-group 1 mode active
!
interface Vlan890
 ip address 172.19.97.179 255.255.255.240
 no shutdown
!
ip default-gateway 172.19.97.177
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

```
hostname SW-HARBOR
!
enable secret Example-Enable-1
username tech privilege 15 secret Example-Tech-1
ip domain-name grecale.example
spanning-tree mode rapid-pvst
!
vlan 830
 name PUBLIC
vlan 840
 name TICKETS
vlan 900
 name NATIVE
vlan 901
 name PARKING
!
ip dhcp snooping
ip dhcp snooping vlan 830,840
no ip dhcp snooping information option
!
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 830
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan 840
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/11
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
!
interface range FastEthernet0/21 - 24, GigabitEthernet0/2
 switchport mode access
 switchport access vlan 901
 shutdown
!
interface GigabitEthernet0/1
 description Trunk to R-HARBOR G0/0/1
 switchport trunk native vlan 900
 switchport trunk allowed vlan 830,840,900
 switchport mode trunk
 ip dhcp snooping trust
!
interface Vlan840
 ip address 172.19.97.162 255.255.255.240
 no shutdown
!
ip default-gateway 172.19.97.161
!
access-list 5 permit 172.19.97.176 0.0.0.15
!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
!
line vty 0 15
 access-class 5 in
 login local
 transport input ssh
```

**The choices that matter.**

- **Line 10 of `PUBLIC-IN`.** The Discover goes from `0.0.0.0` to `255.255.255.255`: without a line of its own, it would be dropped by the implicit `deny`, because line 40 accepts only sources in `172.19.96.0/24`. An inbound ACL examines the packet as soon as it enters the interface, before the router decides where to send it.
- **Line 30** covers `172.19.96.0`–`172.19.99.255`, that is, the whole /22 block, including any networks you add to it later. It also stops the public from pinging their own gateway: that is fine, because the requirements did not ask for that ping to work.
- **SSH and IPv6.** `access-class 5` controls only IPv4. RESEARCH and TICKETS also have IPv6, and without `ipv6 access-class` they could open a session to the routers' IPv6 addresses. MGMT has no IPv6, so the list `VTY-V6` denies everything. The switches have no IPv6 addresses, so they do not need it.
- **The PCs and IPv6.** On PC-RESEARCH1, PC-RESEARCH2, and PC-TICKETS, set the IPv6 configuration to *Automatic*: the prefix and the gateway come from the router's advertisements (SLAAC), without a server.
- **The DR.** Priority 200 counts only at the next election: if R-HARBOR was already the DR, run `clear ip ospf process` on R-HARBOR.
- **The trusted port** on SW-HARBOR is Gi0/1: the server's offers arrive from the router, not from a PC.
- **TANKS and NAT.** SRV-IMAGES has the static translation, so it can also reach the Internet; the sensors cannot, because ACL 1 does not list them. You still need `ip nat inside` on `.820`, for the server.
- **PC-MGMT and test 9.** Its packets go out **without** translation, and the provider does not know where to send the replies. This is what the requirements ask for, but it is not a filter: to really block outgoing traffic you would need an ACL.
- **IPv6 at the harbor.** The ACL for the public is IPv4 only, but VLAN 830 has no global IPv6 addresses: requirement R5 does not include it.

**In Packet Tracer**, `ipv6 access-class` is accepted, but it is not certain that the simulator really blocks the session. If the IPv6 part of test 8 gets in anyway and your line is correct, give yourself the points and write “to try in CML”. `violation restrict` is among the documented commands. DHCP snooping is accepted, but with two VLANs and a relay upstream the simulator may leave the PCs without an address even if the configuration is correct. In that case, compare the lines of SW-HARBOR with the ones above. If they match, the 3 points are yours: enter `no ip dhcp snooping`, renew the addresses, and save it that way, with a note on the documentation page. The other lines of the grid do not change, because you have already checked them.

</details>

### Where to reread

| If you lost points in | Reread |
| --- | --- |
| R1 | [17.2](../lezioni/L17_subnetting_3.md#l17_2), [17.3](../lezioni/L17_subnetting_3.md#l17_3) |
| R2 | [28.5](../lezioni/L28_trunk.md#l28_5), [31.5](../lezioni/L31_rapid_pvst.md#l31_5), [32.5](../lezioni/L32_etherchannel.md#l32_5) |
| R3 | [36.3](../lezioni/L36_inter_vlan.md#l36_3), [43.7](../lezioni/L43_dhcpv4.md#l43_7) |
| R4 | [39.7](../lezioni/L39_ospf.md#l39_7), [40.4](../lezioni/L40_ospf_reti.md#l40_4) |
| R5 | [41.3](../lezioni/L41_ospfv3.md#l41_3), [41.7](../lezioni/L41_ospfv3.md#l41_7) |
| R6 | [45.5](../lezioni/L45_nat.md#l45_5), [45.7](../lezioni/L45_nat.md#l45_7) |
| R7 | [56.5](../lezioni/L56_acl_estese.md#l56_5), [56.7](../lezioni/L56_acl_estese.md#l56_7), [56.8](../lezioni/L56_acl_estese.md#l56_8), [55.8](../lezioni/L55_acl_standard.md#l55_8) |
| R8 | [58.3](../lezioni/L58_snooping_dai.md#l58_3), [57.4](../lezioni/L57_port_security.md#l57_4), [57.6](../lezioni/L57_port_security.md#l57_6) |
| R9 | [67.3](../lezioni/L67_documentazione.md#l67_3), [67.4](../lezioni/L67_documentazione.md#l67_4) |

**What next?** Take one of these files, ask a friend to break it in three places, and find the faults against the clock. It is the practice closest to the real job, and you already know the network.

---

[← Appendix E · From symptom to cause](E_sintomi.md) · [Contents](../README.md#contents)
