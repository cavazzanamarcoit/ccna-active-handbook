<a id="c"></a>

# Appendix C · IOS commands by task

Here the commands are organized by **what you want to do**. Find the line that starts with “I want to…”, check that you are in the right **mode** (look at the prompt), type the **syntax**, replacing the words in CAPITALS, and then use the **check** command: a command without a check is only a hope. The number at the end, for example **27.4**, is a link to the lesson section that explains the command (lesson 27, section 4).

There are 150 tasks. The dot in the middle of a line (·) separates different commands, each on its own line: usually you enter them one after the other, but sometimes they are alternatives, like `shutdown` and `no shutdown`. When the mode changes, the prompts are listed in order. The **Watch out** lines point out the commands that can interrupt the service, delete something, or lock you out. The examples come from the lessons: documentation addresses, `.example` domains, and sample passwords like `Example-Only-Lab-1`, which you must never use on real devices. When a lesson warns you that a command is missing in Packet Tracer, the entry says so too. For the prompt symbols, see [24.4](../lezioni/L24_ios.md#l24_4); for the meaning of a term, use [Appendix A](A_glossario.md#a); for faults, use [Appendix E](E_sintomi.md#e).

**The sections:** [Getting around, getting help, saving](#c_base) · [Names, passwords, users, and SSH](#c_accesso) · [Interfaces, speed, and errors](#c_interfacce) · [VLANs and trunks](#c_vlan) · [Spanning Tree](#c_stp) · [EtherChannel and neighbors](#c_canale) · [Addresses and inter-VLAN routing](#c_l3) · [Static routes](#c_route) · [OSPF and the redundant gateway](#c_ospf) · [DHCP, DNS, and NAT](#c_servizi) · [Logs, time, SNMP, copies, and upgrades](#c_gestione) · [AAA, ACLs, and ports](#c_sicurezza) · [Capturing traffic](#c_diagnosi) · [Beyond the exam: multi-area OSPF, BGP, and QoS](#c_oltre)

<a id="c_base"></a>

## Getting around, getting help, saving

- **I want to enter privileged EXEC mode.** Mode: user EXEC `>`. → [24.4](../lezioni/L24_ios.md#l24_4)
  - Syntax: `enable`
  - Example: `enable`
  - Check: the prompt changes to `#`
- **I want to enter configuration mode.** Mode: privileged EXEC `#`. → [24.4](../lezioni/L24_ios.md#l24_4)
  - Syntax: `configure terminal`
  - Example: `configure terminal`
  - Check: the prompt changes to `(config)#`
- **I want to go straight back to privileged EXEC mode.** Mode: any configuration mode. → [24.4](../lezioni/L24_ios.md#l24_4)
  - Syntax: `end`
  - Example: `end`
  - Check: `#` prompt
- **I want to know what I can type here.** Mode: anywhere. → [24.5](../lezioni/L24_ios.md#l24_5)
  - Syntax: `?` · `LETTERS?` · `COMMAND ?`
  - Example: `show ?`
  - Check: read the list
- **I want to run a `show` command without leaving configuration mode.** Mode: `(config)#` and its submodes. → [24.4](../lezioni/L24_ios.md#l24_4)
  - Syntax: `do COMMAND`
  - Example: `do show running-config`
  - Check: the output appears
- **I want to undo a configuration command.** Mode: the same mode as the command. → [24.4](../lezioni/L24_ios.md#l24_4)
  - Syntax: `no COMMAND`
  - Example: `no shutdown`
  - Check: `show running-config`
- **I want to avoid the wait after a mistyped word.** Mode: `(config)#`. → [24.5](../lezioni/L24_ios.md#l24_5), [44.7](../lezioni/L44_dns.md#l44_7)
  - Syntax: `no ip domain-lookup`
  - Example: `no ip domain-lookup`
  - Check: a mistyped word gives an error right away
  - **Watch out:** do not use it on a router that has to resolve names or act as a DNS server for the clients. There, use `transport preferred none` on the console and VTY lines instead.
- **I want to know the version, the model, and the name of the system image file.** Mode: `#`. → [24.5](../lezioni/L24_ios.md#l24_5)
  - Syntax: `show version`
  - Example: `show version`
  - Check: read the output
- **I want to see the running configuration.** Mode: `#`. → [24.6](../lezioni/L24_ios.md#l24_6), [35.4](../lezioni/L35_primo_router.md#l35_4)
  - Syntax: `show running-config`
  - Example: `show running-config interface GigabitEthernet0/0/1`
  - Check: read the output
- **I want to find a line in a long output.** Mode: `#`. → [31.4](../lezioni/L31_rapid_pvst.md#l31_4), [54.6](../lezioni/L54_aaa.md#l54_6)
  - Syntax: `show … | include TEXT` · `show … | begin TEXT` · `show … | section TEXT`
  - Example: `show running-config | section aaa`
  - Check: read the output
- **I want to save the configuration.** Mode: `#`. → [24.6](../lezioni/L24_ios.md#l24_6)
  - Syntax: `copy running-config startup-config`
  - Example: `copy running-config startup-config`
  - Check: `show startup-config`
- **I want to go back to the factory state.** Mode: `#`. → [24.6](../lezioni/L24_ios.md#l24_6)
  - Syntax: `erase startup-config` · `reload`
  - Example: `erase startup-config` · `reload`
  - Check: after the restart, IOS offers the initial configuration dialog
  - **Watch out:** you lose the whole configuration, so make a copy first. Answer **no** to the `Save?` question. On switches, the VLANs stay in the `vlan.dat` file ([27.3](../lezioni/L27_vlan.md#l27_3)).

<a id="c_accesso"></a>

## Names, passwords, users, and SSH

- **I want to give the device a name.** Mode: `(config)#`. → [24.7](../lezioni/L24_ios.md#l24_7), [25.7](../lezioni/L25_configurazione_base_ssh.md#l25_7)
  - Syntax: `hostname NAME`
  - Example: `hostname SW1-OFFICE`
  - Check: the prompt changes
- **I want to protect privileged EXEC mode.** Mode: `(config)#`. → [25.3](../lezioni/L25_configurazione_base_ssh.md#l25_3)
  - Syntax: `enable secret PASSWORD`
  - Example: `enable secret Example-Only-Lab-1`
  - Check: `show running-config`
- **I want to create a local user.** Mode: `(config)#`. → [25.4](../lezioni/L25_configurazione_base_ssh.md#l25_4), [54.6](../lezioni/L54_aaa.md#l54_6)
  - Syntax: `username NAME privilege LEVEL secret PASSWORD`
  - Example: `username emergency privilege 15 secret Example-Only-Lab-8`
  - Check: a test login
- **I want to ask for a username and password on the console.** Mode: `(config)#`, then `(config-line)#`. → [25.4](../lezioni/L25_configurazione_base_ssh.md#l25_4)
  - Syntax: `line console 0` · `login local`
  - Example: `line console 0` · `login local`
  - Check: log out and log in again
  - **Watch out:** create a local user first, or you will be locked out.
- **I want to close sessions that someone left open.** Mode: `(config)#`, then `(config-line)#`. → [25.3](../lezioni/L25_configurazione_base_ssh.md#l25_3)
  - Syntax: `line console 0` or `line vty 0 15` · `exec-timeout MINUTES SECONDS`
  - Example: `line vty 0 15` · `exec-timeout 5 0`
  - Check: `show running-config`
- **I want to obscure the passwords stored in plaintext.** Mode: `(config)#`. → [25.3](../lezioni/L25_configurazione_base_ssh.md#l25_3)
  - Syntax: `service password-encryption`
  - Example: `service password-encryption`
  - Check: `show running-config`
- **I want to show a warning to anyone who connects.** Mode: `(config)#`. → [25.7](../lezioni/L25_configurazione_base_ssh.md#l25_7)
  - Syntax: `banner motd # TEXT #`
  - Example: `banner motd # Authorized personnel only. #`
  - Check: a test login
- **I want to give a Layer 2 switch a management address.** Mode: `(config)#`, then `(config-if)#`. → [25.5](../lezioni/L25_configurazione_base_ssh.md#l25_5)
  - Syntax: `interface vlan ID` · `ip address ADDRESS MASK` · `no shutdown`
  - Example: `interface vlan 99` · `ip address 192.168.10.226 255.255.255.240` · `no shutdown`
  - Check: `show ip interface brief`
- **I want to let a Layer 2 switch reply to other networks.** Mode: `(config)#`. → [25.5](../lezioni/L25_configurazione_base_ssh.md#l25_5)
  - Syntax: `ip default-gateway ADDRESS`
  - Example: `ip default-gateway 192.168.10.225`
  - Check: a ping to the switch from a PC on another network
- **I want to turn on SSH.** Mode: `(config)#`. → [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6)
  - Syntax: `hostname NAME` · `ip domain-name DOMAIN` · `crypto key generate rsa` · `ip ssh version 2`
  - Example: `hostname SW1-OFFICE` · `ip domain-name rossisgarage.example` · `crypto key generate rsa` (answer the question about the key length with `2048`) · `ip ssh version 2`
  - Check: `show ip ssh`
  - **Watch out:** SSH version 2 needs a key of at least 768 bits in old versions and 2048 bits in recent versions of IOS XE (from 17.10 or 17.11: the Cisco documents do not agree). If the router suggests 512, do not accept it.
- **I want to accept only SSH for remote access.** Mode: `(config)#`, then `(config-line)#`. → [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6)
  - Syntax: `line vty 0 15` · `login local` · `transport input ssh`
  - Example: `line vty 0 15` · `login local` · `transport input ssh`
  - Check: an SSH login works, a Telnet one is refused; `show running-config | section line vty`
  - **Watch out:** create the local user and the keys first, and keep your current session open until a second one works.
- **I want to limit who can open a session.** Mode: `(config)#`, then `(config-line)#`. → [55.8](../lezioni/L55_acl_standard.md#l55_8)
  - Syntax: `line vty 0 15` · `access-class ACL in`
  - Example: `line vty 0 15` · `access-class MGMT-VTY in`
  - Check: try a **second** session, then save
  - If the switch rejects the name of the ACL, put the same entry in a numbered ACL from 1 to 99: some guides, such as the one for the Catalyst 9300, allow only numbered ACLs on the VTY lines.
  - **Watch out:** if the ACL does not permit your address, you will be locked out, so do not close your current session before the test. `access-class` checks only IPv4: for IPv6 you also need `ipv6 access-class` ([56.8](../lezioni/L56_acl_estese.md#l56_8)).

<a id="c_interfacce"></a>

## Interfaces, speed, and errors

- **I want to describe a port.** Mode: `(config-if)#`. → [26.2](../lezioni/L26_interfacce.md#l26_2)
  - Syntax: `description TEXT`
  - Example: `description Office PC 3`
  - Check: `show interfaces status`
- **I want to turn a port on or off.** Mode: `(config-if)#`. → [26.2](../lezioni/L26_interfacce.md#l26_2)
  - Syntax: `no shutdown` · `shutdown`
  - Example: `no shutdown`
  - Check: `show interfaces status`
  - **Watch out:** if you shut down the port that carries your remote connection, you lose the connection and have to use the console.
- **I want to configure several ports at once.** Mode: `(config)#`, then `(config-if-range)#`. → [26.2](../lezioni/L26_interfacce.md#l26_2), [27.4](../lezioni/L27_vlan.md#l27_4)
  - Syntax: `interface range LIST`
  - Example: `interface range fastEthernet 0/1 - 6`
  - Check: `show running-config`
- **I want to set speed and duplex by hand at both ends.** Mode: `(config-if)#`. → [26.4](../lezioni/L26_interfacce.md#l26_4)
  - Syntax: `speed SPEED` · `duplex MODE`
  - Example: `speed 100` · `duplex full`
  - Check: `show interfaces status`
- **I want to go back to auto-negotiation.** Mode: `(config-if)#`. → [26.4](../lezioni/L26_interfacce.md#l26_4), [26.6](../lezioni/L26_interfacce.md#l26_6)
  - Syntax: `speed auto` · `duplex auto`
  - Example: `speed auto` · `duplex auto`
  - Check: `show interfaces status` (`a-full`, `a-100`, or `a-1000`)
- **I want to see the status of all the ports on a switch.** Mode: `#`. → [26.3](../lezioni/L26_interfacce.md#l26_3)
  - Syntax: `show interfaces status`
  - Example: `show interfaces status`
  - Check: read the output
- **I want to look for errors on a port.** Mode: `#`. → [26.5](../lezioni/L26_interfacce.md#l26_5)
  - Syntax: `show interfaces PORT`
  - Example: `show interfaces FastEthernet0/3`
  - Check: `CRC`, `runts`, and `late collision` at zero, or not increasing
- **I want to clear the counters and see whether the errors increase.** Mode: `#`. → [26.5](../lezioni/L26_interfacce.md#l26_5)
  - Syntax: `clear counters PORT`
  - Example: `clear counters FastEthernet0/3`
  - Check: `show interfaces FastEthernet0/3`
  - Packet Tracer: `clear counters` may be missing; in that case, compare two readings of `show interfaces PORT` (26.8).
- **I want to measure the light level of a fiber transceiver.** Mode: `#`. → [26.7](../lezioni/L26_interfacce.md#l26_7)
  - Syntax: `show interfaces transceiver`
  - Example: `show interfaces transceiver`
  - Check: received power within the thresholds
  - Packet Tracer: the command does not exist (26.7).
- **I want to see which MAC addresses the switch has learned.** Mode: `#`. → [12.7](../lezioni/L12_switch.md#l12_7), [60.5](../lezioni/L60_virtualizzazione.md#l60_5)
  - Syntax: `show mac address-table`
  - Example: `show mac address-table interface FastEthernet0/5`
  - Check: read the output
- **I want to see how much PoE power is in use.** Mode: `#`. → [29.5](../lezioni/L29_bordo_rete.md#l29_5)
  - Syntax: `show power inline`
  - Example: `show power inline`
  - Check: read the output
  - Packet Tracer: the 2960 has no PoE and does not accept `power inline` (29.5).
- **I want to control PoE on a port.** Mode: `(config-if)#`. → [29.5](../lezioni/L29_bordo_rete.md#l29_5)
  - Syntax: `power inline auto` · `power inline auto max MILLIWATTS` · `power inline never`
  - Example: `power inline auto max 15400`
  - Check: `show power inline`
  - Packet Tracer: the 2960 has no PoE and does not accept `power inline` (29.5).

<a id="c_vlan"></a>

## VLANs and trunks

- **I want to create a VLAN.** Mode: `(config)#`, then `(config-vlan)#`. → [27.4](../lezioni/L27_vlan.md#l27_4)
  - Syntax: `vlan ID` · `name NAME`
  - Example: `vlan 10` · `name OFFICE`
  - Check: `show vlan brief`
- **I want to put a port in a VLAN.** Mode: `(config-if)#`. → [27.4](../lezioni/L27_vlan.md#l27_4)
  - Syntax: `switchport mode access` · `switchport access vlan ID`
  - Example: `switchport mode access` · `switchport access vlan 10`
  - Check: `show vlan brief`
- **I want to check a port in detail.** Mode: `#`. → [27.5](../lezioni/L27_vlan.md#l27_5)
  - Syntax: `show interfaces PORT switchport`
  - Example: `show interfaces fastEthernet 0/1 switchport`
  - Check: *Administrative* and *Operational Mode*
- **I want to connect a phone and a PC to the same port.** Mode: `(config-if)#`. → [29.4](../lezioni/L29_bordo_rete.md#l29_4)
  - Syntax: `switchport voice vlan ID`
  - Example: `switchport mode access` · `switchport access vlan 10` · `switchport voice vlan 50`
  - Check: `show interfaces fastEthernet 0/1 switchport`
- **I want to configure a trunk.** Mode: `(config-if)#`. → [28.5](../lezioni/L28_trunk.md#l28_5)
  - Syntax: `switchport mode trunk` · `switchport trunk native vlan ID` · `switchport trunk allowed vlan LIST`
  - Example: `switchport mode trunk` · `switchport trunk native vlan 999` · `switchport trunk allowed vlan 10,20,30,40,99,999`
  - Check: `show interfaces trunk`
  - **Watch out:** `allowed vlan` **replaces** the whole list: to add a VLAN, use `add`. The native VLAN must be the same at both ends.
- **I want to add a VLAN to a trunk without removing the others.** Mode: `(config-if)#`. → [28.5](../lezioni/L28_trunk.md#l28_5), [29.4](../lezioni/L29_bordo_rete.md#l29_4)
  - Syntax: `switchport trunk allowed vlan add ID`
  - Example: `switchport trunk allowed vlan add 50,60`
  - Check: `show interfaces trunk`
- **I want to turn off trunk negotiation (DTP).** Mode: `(config-if)#`. → [28.6](../lezioni/L28_trunk.md#l28_6)
  - Syntax: `switchport nonegotiate`
  - Example: `switchport mode trunk` · `switchport nonegotiate`
  - Check: `show interfaces gigabitEthernet 0/1 switchport`
- **I want to park an unused port.** Mode: `(config-if)#`. → [29.8](../lezioni/L29_bordo_rete.md#l29_8)
  - Syntax: `switchport mode access` · `switchport access vlan ID` · `shutdown`
  - Example: `switchport mode access` · `switchport access vlan 998` · `shutdown`
  - Check: `show interfaces status`

<a id="c_stp"></a>

## Spanning Tree

- **I want to use Rapid PVST+.** Mode: `(config)#`. → [31.4](../lezioni/L31_rapid_pvst.md#l31_4)
  - Syntax: `spanning-tree mode rapid-pvst`
  - Example: `spanning-tree mode rapid-pvst`
  - Check: `show spanning-tree summary`
- **I want to choose the root bridge and its backup.** Mode: `(config)#`. → [31.4](../lezioni/L31_rapid_pvst.md#l31_4)
  - Syntax: `spanning-tree vlan LIST root primary` · `spanning-tree vlan LIST root secondary`
  - Example: `spanning-tree vlan 1-4094 root primary`
  - Check: `show spanning-tree vlan 10` (the root shows `This bridge is the root`)
  - Packet Tracer: in the lab, use the range `1-1005` (31.8).
- **I want to set the priority by hand (multiples of 4096).** Mode: `(config)#`. → [31.4](../lezioni/L31_rapid_pvst.md#l31_4)
  - Syntax: `spanning-tree vlan ID priority VALUE`
  - Example: `spanning-tree vlan 10 priority 8192`
  - Check: `show spanning-tree vlan 10`
- **I want to remove the wait on the ports for PCs.** Mode: `(config-if)#`. → [31.5](../lezioni/L31_rapid_pvst.md#l31_5)
  - Syntax: `spanning-tree portfast`
  - Example: `spanning-tree portfast`
  - Check: `show spanning-tree vlan 10` (type `P2p Edge`)
  - **Watch out:** use it only toward PCs, printers, and similar devices, never toward another switch: you could create a loop.
- **I want to shut down the port if someone plugs a switch into it.** Mode: `(config-if)#` or `(config)#`. → [31.6](../lezioni/L31_rapid_pvst.md#l31_6)
  - Syntax: `spanning-tree bpduguard enable` · `spanning-tree portfast bpduguard default`
  - Example: `spanning-tree bpduguard enable`
  - Check: `show running-config interface PORT`; after it has triggered, `show interfaces status err-disabled`
  - Packet Tracer: use `show interfaces status`, without `err-disabled` (31.8).
- **I want to keep the root bridge from ending up behind a port.** Mode: `(config-if)#`. → [31.7](../lezioni/L31_rapid_pvst.md#l31_7)
  - Syntax: `spanning-tree guard root`
  - Example: `spanning-tree guard root`
  - Check: `show spanning-tree inconsistentports`
- **I want to protect myself when BPDUs stop arriving.** Mode: `(config-if)#`. → [31.7](../lezioni/L31_rapid_pvst.md#l31_7)
  - Syntax: `spanning-tree guard loop`
  - Example: `spanning-tree guard loop`
  - Check: `show spanning-tree inconsistentports`
- **I want to bring back an err-disabled port after removing the cause.** Mode: `(config-if)#`. → [31.6](../lezioni/L31_rapid_pvst.md#l31_6)
  - Syntax: `shutdown` · `no shutdown`
  - Example: `shutdown` · `no shutdown`
  - Check: `show interfaces status`
  - **Watch out:** remove the cause first: if it is still there, the port shuts down again.
- **I want to have an err-disabled port come back by itself after a while.** Mode: `(config)#`. → [31.6](../lezioni/L31_rapid_pvst.md#l31_6), [57.5](../lezioni/L57_port_security.md#l57_5)
  - Syntax: `errdisable recovery cause CAUSE` · `errdisable recovery interval SECONDS`
  - Example: `errdisable recovery cause bpduguard` · `errdisable recovery interval 300`
  - Check: `show errdisable recovery`
  - Packet Tracer does not have `errdisable recovery`: you bring the port back by hand (31.6).

<a id="c_canale"></a>

## EtherChannel and neighbors

- **I want to combine several ports into an LACP channel.** Mode: `(config-if-range)#`. → [32.5](../lezioni/L32_etherchannel.md#l32_5)
  - Syntax: `channel-group NUMBER mode active`
  - Example: `channel-group 1 mode active`
  - Check: `show etherchannel summary` (channel `SU`, ports `P`)
- **I want to build a Layer 3 channel.** Mode: `(config)#`, then `(config-if-range)#` and `(config-if)#`. → [32.7](../lezioni/L32_etherchannel.md#l32_7)
  - Syntax: `no switchport` · `channel-group NUMBER mode active` · `interface port-channel NUMBER` · `ip address ADDRESS MASK`
  - Example: `no switchport` · `channel-group 2 mode active` · `interface port-channel 2` · `ip address 10.20.0.1 255.255.255.252`
  - Check: `show etherchannel summary` (flags `RU`)
- **I want to change the load-balancing method.** Mode: `(config)#`. → [32.6](../lezioni/L32_etherchannel.md#l32_6)
  - Syntax: `port-channel load-balance METHOD`
  - Example: `port-channel load-balance src-dst-ip`
  - Check: `show etherchannel load-balance`
- **I want to see the Cisco neighbors.** Mode: `#`. → [33.3](../lezioni/L33_cdp_lldp.md#l33_3)
  - Syntax: `show cdp neighbors` · `show cdp neighbors PORT detail`
  - Example: `show cdp neighbors gigabitEthernet 0/1 detail`
  - Check: read the output
- **I want to turn on LLDP and see neighbors of any brand.** Mode: `(config)#`, then `#`. → [33.4](../lezioni/L33_cdp_lldp.md#l33_4)
  - Syntax: `lldp run` · `show lldp neighbors`
  - Example: `lldp run`
  - Check: `show lldp neighbors`
- **I want to keep a port from announcing my device.** Mode: `(config-if)#`. → [33.6](../lezioni/L33_cdp_lldp.md#l33_6)
  - Syntax: `no cdp enable` · `no lldp transmit` · `no lldp receive`
  - Example: `no cdp enable`
  - Check: `show cdp neighbors`, from the other side

<a id="c_l3"></a>

## Addresses and inter-VLAN routing

- **I want to give an interface an IPv4 address.** Mode: `(config-if)#`. → [35.3](../lezioni/L35_primo_router.md#l35_3)
  - Syntax: `ip address ADDRESS MASK` · `no shutdown`
  - Example: `ip address 192.168.10.161 255.255.255.224` · `no shutdown`
  - Check: `show ip interface brief`
- **I want to turn on IPv6 routing.** Mode: `(config)#`. → [35.6](../lezioni/L35_primo_router.md#l35_6)
  - Syntax: `ipv6 unicast-routing`
  - Example: `ipv6 unicast-routing`
  - Check: `show ipv6 route`
- **I want to assign the IPv6 addresses.** Mode: `(config-if)#`. → [35.6](../lezioni/L35_primo_router.md#l35_6)
  - Syntax: `ipv6 address ADDRESS/PREFIX` · `ipv6 address fe80::N link-local`
  - Example: `ipv6 address 2001:db8:4f2a:1010::1/64` · `ipv6 address fe80::1 link-local`
  - Check: `show ipv6 interface brief`
- **I want to build a router-on-a-stick.** Mode: `(config)#`, then `(config-subif)#`. → [36.3](../lezioni/L36_inter_vlan.md#l36_3)
  - Syntax: `interface PORT.VLAN` · `encapsulation dot1Q VLAN` · `ip address ADDRESS MASK`
  - Example: `interface GigabitEthernet0/0/1.10` · `encapsulation dot1Q 10` · `ip address 192.168.10.161 255.255.255.224`
  - Check: `show ip interface brief`
- **I want to specify the native VLAN on the router.** Mode: `(config-subif)#`. → [36.3](../lezioni/L36_inter_vlan.md#l36_3)
  - Syntax: `encapsulation dot1Q VLAN native`
  - Example: `encapsulation dot1Q 999 native`
  - Check: `show running-config`
- **I want to make a Layer 3 switch route.** Mode: `(config)#`, then `(config-if)#`. → [36.5](../lezioni/L36_inter_vlan.md#l36_5)
  - Syntax: `ip routing` · `interface vlan ID` · `ip address ADDRESS MASK` · `no shutdown`
  - Example: `ip routing` · `interface vlan 10` · `ip address 10.20.10.1 255.255.255.0` · `no shutdown`
  - Check: `show ip route`
  - `ip routing` is off by default on many Layer 3 switches, even recent ones such as the Catalyst 9300: always check it.
- **I want to turn a Layer 3 switch port into a routed port.** Mode: `(config-if)#`. → [36.5](../lezioni/L36_inter_vlan.md#l36_5)
  - Syntax: `no switchport`
  - Example: `no switchport`
  - Check: `show ip interface brief`
  - **Watch out:** the port goes down and comes back up, leaves its VLAN, and may lose its previous configuration: do not do this on the port you are connected through.
- **I want to see the known IP–MAC pairs.** Mode: `#`. → [37.8](../lezioni/L37_statiche_ipv4.md#l37_8), [38.4](../lezioni/L38_statiche_ipv6.md#l38_4)
  - Syntax: `show ip arp` · `show ipv6 neighbors`
  - Example: `show ip arp`
  - Check: read the output

<a id="c_route"></a>

## Static routes

- **I want to read the routing table, or the entry for one address.** Mode: `#`. → [34.3](../lezioni/L34_router_decide.md#l34_3), [34.5](../lezioni/L34_router_decide.md#l34_5)
  - Syntax: `show ip route` · `show ip route ADDRESS`
  - Example: `show ip route 10.1.5.200`
  - Check: read the output
- **I want to configure the default route.** Mode: `(config)#`. → [37.3](../lezioni/L37_statiche_ipv4.md#l37_3)
  - Syntax: `ip route 0.0.0.0 0.0.0.0 NEXT-HOP`
  - Example: `ip route 0.0.0.0 0.0.0.0 192.168.10.246`
  - Check: `show ip route static` (`S*` line)
- **I want to configure a network route.** Mode: `(config)#`. → [37.5](../lezioni/L37_statiche_ipv4.md#l37_5)
  - Syntax: `ip route NETWORK MASK NEXT-HOP`
  - Example: `ip route 192.168.10.128 255.255.255.224 192.168.10.242`
  - Check: `show ip route static`
- **I want to configure a route for a single host.** Mode: `(config)#`. → [37.7](../lezioni/L37_statiche_ipv4.md#l37_7)
  - Syntax: `ip route ADDRESS 255.255.255.255 NEXT-HOP`
  - Example: `ip route 203.0.113.45 255.255.255.255 10.0.2.1`
  - Check: `show ip route static`
- **I want to prepare a backup path (floating route).** Mode: `(config)#`. → [37.7](../lezioni/L37_statiche_ipv4.md#l37_7)
  - Syntax: `ip route NETWORK MASK NEXT-HOP DISTANCE`
  - Example: `ip route 0.0.0.0 0.0.0.0 10.0.2.1 10`
  - Check: shut down the main path and run `show ip route` again
  - **Watch out:** if the router also has a default route that is not the backup itself, specify both the interface **and** the next hop, for example `ip route 192.168.10.128 255.255.255.224 GigabitEthernet0/0/2 192.168.10.242`: with the next hop alone, the main route may stay in the table even when its link is down (37.6).
  - Packet Tracer does not accept an interface and a next hop together in IPv4 (37.6).
- **I want to configure an IPv6 route.** Mode: `(config)#`. → [38.3](../lezioni/L38_statiche_ipv6.md#l38_3)
  - Syntax: `ipv6 route PREFIX/N NEXT-HOP`
  - Example: `ipv6 route 2001:db8:4f2a:1060::/64 2001:db8:4f2a:10f0::2`
  - Check: `show ipv6 route static`
- **I want to use a link-local next hop.** Mode: `(config)#`. → [38.4](../lezioni/L38_statiche_ipv6.md#l38_4)
  - Syntax: `ipv6 route PREFIX/N INTERFACE LINK-LOCAL`
  - Example: `ipv6 route ::/0 GigabitEthernet0/0/0 fe80::1`
  - Check: `show ipv6 route static`
- **I want to test a path as if I were on another network.** Mode: `#`. → [37.4](../lezioni/L37_statiche_ipv4.md#l37_4), [65.5](../lezioni/L65_troubleshooting.md#l65_5)
  - Syntax: `ping ADDRESS source INTERFACE`
  - Example: `ping 203.0.113.80 source GigabitEthernet0/0/1.10`
  - Check: `!!!!!`
- **I want to look for intermittent packet loss, or an MTU problem.** Mode: `#`. → [65.5](../lezioni/L65_troubleshooting.md#l65_5)
  - Syntax: `ping ADDRESS repeat N` · `ping ADDRESS size BYTES df-bit`
  - Example: `ping 192.168.10.130 size 1500 df-bit`
  - Check: success rate; `M` = packet too big
- **I want to see the routers along the path.** Mode: `#`. → [65.5](../lezioni/L65_troubleshooting.md#l65_5), [21.4](../lezioni/L21_icmp_ping_traceroute.md#l21_4)
  - Syntax: `traceroute ADDRESS` · `traceroute ADDRESS source INTERFACE`
  - Example: `traceroute 192.168.10.130`
  - Check: read the output

<a id="c_ospf"></a>

## OSPF and the redundant gateway

- **I want to turn on OSPFv2 with network statements.** Mode: `(config)#`, then `(config-router)#`. → [39.7](../lezioni/L39_ospf.md#l39_7)
  - Syntax: `router ospf PROCESS` · `router-id ID` · `network NETWORK WILDCARD area AREA`
  - Example: `router ospf 1` · `router-id 1.1.1.1` · `network 10.0.13.0 0.0.0.3 area 0`
  - Check: `show ip protocols` · `show ip ospf neighbor`
- **I want to turn on OSPF from inside the interface.** Mode: `(config-if)#`. → [39.7](../lezioni/L39_ospf.md#l39_7)
  - Syntax: `ip ospf PROCESS area AREA`
  - Example: `ip ospf 1 area 0`
  - Check: `show ip ospf interface brief`
- **I want to stop sending Hellos toward a LAN.** Mode: `router ospf PROCESS`, that is, `(config-router)#`. → [39.7](../lezioni/L39_ospf.md#l39_7)
  - Syntax: `passive-interface INTERFACE`
  - Example: `passive-interface GigabitEthernet0/0/1`
  - Check: `show ip protocols`
- **I want to advertise my default route.** Mode: `router ospf PROCESS`, that is, `(config-router)#`. → [39.7](../lezioni/L39_ospf.md#l39_7)
  - Syntax: `default-information originate`
  - Example: `default-information originate`
  - Check: `show ip route ospf` on the other routers (`O*E2` line)
- **I want to make OSPF distinguish between speeds above 100 Mbit/s.** Mode: `router ospf PROCESS`, that is, `(config-router)#`, on **all** the routers. → [39.5](../lezioni/L39_ospf.md#l39_5)
  - Syntax: `auto-cost reference-bandwidth MBIT`
  - Example: `auto-cost reference-bandwidth 10000`
  - Check: `show ip ospf interface brief`
- **I want to change the cost of just one interface.** Mode: `(config-if)#`. → [39.5](../lezioni/L39_ospf.md#l39_5)
  - Syntax: `ip ospf cost COST`
  - Example: `ip ospf cost 50`
  - Check: `show ip ospf interface brief`
- **I want to see the neighbors and their state.** Mode: `#`. → [39.8](../lezioni/L39_ospf.md#l39_8), [40.5](../lezioni/L40_ospf_reti.md#l40_5)
  - Syntax: `show ip ospf neighbor`
  - Example: `show ip ospf neighbor`
  - Check: `FULL`, or `2WAY/DROTHER`
- **I want to avoid the election when there are only two routers.** Mode: `(config-if)#`, on **both** sides. → [40.8](../lezioni/L40_ospf_reti.md#l40_8)
  - Syntax: `ip ospf network point-to-point`
  - Example: `ip ospf network point-to-point`
  - Check: `show ip ospf interface brief` (state `P2P`)
  - Packet Tracer: the state may be `POINT`; if the neighbors do not come back up, save and reload both routers (40.9).
- **I want to decide which router becomes the DR.** Mode: `(config-if)#`. → [40.4](../lezioni/L40_ospf_reti.md#l40_4)
  - Syntax: `ip ospf priority VALUE` on the router you choose; then, from `#`, `clear ip ospf process` on the **current DR**
  - Example: `ip ospf priority 100` on the router you choose; then `clear ip ospf process` on the current DR
  - Check: `show ip ospf neighbor` (role `DR` or `BDR`)
  - **Watch out:** the election does not run again by itself, and `clear` on the router you chose is not enough: it finds a DR already in place and accepts it. If the chosen router is only the BDR after the first `clear`, repeat the command on the new DR. `clear ip ospf process` drops all of the router's adjacencies for a few seconds: use it only when an interruption is acceptable.
- **I want to check the Hello timer, the dead timer, and the network type.** Mode: `#`. → [40.6](../lezioni/L40_ospf_reti.md#l40_6)
  - Syntax: `show ip ospf interface INTERFACE`
  - Example: `show ip ospf interface GigabitEthernet0/0/2`
  - Check: the values are the same on both sides
- **I want to turn on OSPFv3.** Mode: `(config)#`, `(config-rtr)#`, then `(config-if)#`. → [41.4](../lezioni/L41_ospfv3.md#l41_4)
  - Syntax: `ipv6 unicast-routing` · `ipv6 router ospf PROCESS` · `router-id ID` · `ipv6 ospf PROCESS area AREA`
  - Example: `ipv6 unicast-routing` · `ipv6 router ospf 1` · `router-id 1.1.1.1` · `ipv6 ospf 1 area 0`
  - Check: `show ipv6 ospf neighbor`
- **I want to see the learned IPv6 routes.** Mode: `#`. → [41.4](../lezioni/L41_ospfv3.md#l41_4)
  - Syntax: `show ipv6 route ospf`
  - Example: `show ipv6 route ospf`
  - Check: read the output
- **I want to share the gateway with HSRP.** Mode: `(config-subif)#`. → [42.4](../lezioni/L42_hsrp_vrrp.md#l42_4)
  - Syntax: `standby version 2` · `standby GROUP ip VIP` · `standby GROUP priority VALUE` · `standby GROUP preempt`
  - Example: `standby version 2` · `standby 10 ip 192.168.10.161` · `standby 10 priority 110` · `standby 10 preempt`
  - Check: `show standby brief`
- **I want to share the gateway with VRRP instead.** Mode: `(config-subif)#`. → [42.7](../lezioni/L42_hsrp_vrrp.md#l42_7)
  - Syntax: `vrrp GROUP ip VIP` · `vrrp GROUP priority VALUE`
  - Example: `vrrp 10 ip 192.168.10.161` · `vrrp 10 priority 110`
  - Check: `show vrrp brief`
  - Packet Tracer: only from version 9.2, for IPv4, and not on all devices (42.8).

<a id="c_servizi"></a>

## DHCP, DNS, and NAT

- **I want to exclude the fixed addresses from DHCP.** Mode: `(config)#`, **before** the pool. → [43.5](../lezioni/L43_dhcpv4.md#l43_5)
  - Syntax: `ip dhcp excluded-address FIRST LAST`
  - Example: `ip dhcp excluded-address 192.168.10.161 192.168.10.174`
  - Check: `show running-config`
- **I want to hand out addresses.** Mode: `(config)#`, then `(dhcp-config)#`. → [43.5](../lezioni/L43_dhcpv4.md#l43_5)
  - Syntax: `ip dhcp pool NAME` · `network NETWORK MASK` · `default-router GATEWAY` · `dns-server DNS` · `lease DAYS`
  - Example: `ip dhcp pool OFFICE` · `network 192.168.10.160 255.255.255.224` · `default-router 192.168.10.161` · `dns-server 192.168.10.246` · `lease 1`
  - Check: `show ip dhcp binding`
  - Packet Tracer: rely on `lease` and `domain-name` only from version 9.2 (43.9).
- **I want to see how many addresses are left.** Mode: `#`. → [43.6](../lezioni/L43_dhcpv4.md#l43_6)
  - Syntax: `show ip dhcp pool` · `show ip dhcp conflict`
  - Example: `show ip dhcp pool`
  - Check: read the output
- **I want to forward requests to a remote server.** Mode: `(config-if)#`, on the client side. → [43.7](../lezioni/L43_dhcpv4.md#l43_7)
  - Syntax: `ip helper-address SERVER`
  - Example: `ip helper-address 10.50.99.10`
  - Check: `show ip interface GigabitEthernet0/0/1.10 | include Helper`
- **I want to have the router get its address through DHCP.** Mode: `(config-if)#`. → [43.8](../lezioni/L43_dhcpv4.md#l43_8)
  - Syntax: `ip address dhcp`
  - Example: `ip address dhcp`
  - Check: `show ip interface brief`
- **I want to have the router use a DNS server.** Mode: `(config)#`. → [44.7](../lezioni/L44_dns.md#l44_7)
  - Syntax: `ip domain-lookup` · `ip name-server ADDRESS`
  - Example: `ip domain-lookup` · `ip name-server 203.0.113.53`
  - Check: a ping to a name, for example `ping www.rossisgarage.example`
- **I want to define an internal name and answer the clients.** Mode: `(config)#`. → [44.7](../lezioni/L44_dns.md#l44_7)
  - Syntax: `ip host NAME ADDRESS` · `ip dns server`
  - Example: `ip host shopapp.rossisgarage.example 192.168.10.170` · `ip dns server`
  - Check: `show hosts`
  - Packet Tracer: `ip dns server` is missing; use a Server-PT (44.8).
- **I want to tell NAT which side is inside and which is outside.** Mode: `(config-if)#`. → [45.5](../lezioni/L45_nat.md#l45_5)
  - Syntax: `ip nat inside` · `ip nat outside`
  - Example: `ip nat outside`
  - Check: `show ip nat statistics`
- **I want to send everyone to the Internet with a single address (PAT).** Mode: `(config)#`. → [45.5](../lezioni/L45_nat.md#l45_5)
  - Syntax: `access-list N permit NETWORK WILDCARD` · `ip nat inside source list N interface INTERFACE overload`
  - Example: `access-list 1 permit 192.168.10.0 0.0.0.255` · `ip nat inside source list 1 interface GigabitEthernet0/0/0 overload`
  - Check: `show ip nat translations`
- **I want to publish a server (static NAT).** Mode: `(config)#`. → [45.7](../lezioni/L45_nat.md#l45_7)
  - Syntax: `ip nat inside source static INTERNAL PUBLIC`
  - Example: `ip nat inside source static 10.1.1.20 203.0.113.67`
  - Check: `show ip nat translations`
  - **Watch out:** the server becomes reachable from the Internet: limit the ports with an ACL or a firewall.
- **I want to use a group of addresses (dynamic NAT).** Mode: `(config)#`. → [45.7](../lezioni/L45_nat.md#l45_7)
  - Syntax: `ip nat pool NAME FIRST LAST netmask MASK` · `ip nat inside source list N pool NAME`
  - Example: `ip nat pool BRUNI 203.0.113.68 203.0.113.70 netmask 255.255.255.248` · `ip nat inside source list 10 pool BRUNI`
  - Check: `show ip nat statistics`
- **I want to remove the old translations.** Mode: `#`. → [45.8](../lezioni/L45_nat.md#l45_8)
  - Syntax: `clear ip nat translation *`
  - Example: `clear ip nat translation *`
  - Check: `show ip nat translations`
  - **Watch out:** connections in progress will be interrupted.

<a id="c_gestione"></a>

## Logs, time, SNMP, copies, and upgrades

- **I want to read the log messages stored in memory.** Mode: `#`. → [46.4](../lezioni/L46_syslog_ntp.md#l46_4)
  - Syntax: `show logging`
  - Example: `show logging`
  - Check: read the output
- **I want to send the logs to a server.** Mode: `(config)#`. → [46.4](../lezioni/L46_syslog_ntp.md#l46_4)
  - Syntax: `logging host SERVER` · `logging trap LEVEL`
  - Example: `logging host 192.168.10.234` · `logging trap informational`
  - Check: `show logging`
  - Packet Tracer: in versions before 9.2, `logging trap` may accept only `debugging` (46.8).
- **I want to see the logs in my SSH session.** Mode: `#`. → [46.4](../lezioni/L46_syslog_ntp.md#l46_4)
  - Syntax: `terminal monitor`
  - Example: `terminal monitor`
  - Check: unplug a test cable
- **I want to set the time zone and daylight saving time.** Mode: `(config)#`. → [46.5](../lezioni/L46_syslog_ntp.md#l46_5)
  - Syntax: `clock timezone NAME HOURS MINUTES` · `clock summer-time NAME recurring …`
  - Example: `clock timezone CET 1 0` · `clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00`
  - Check: `show clock detail`
  - Packet Tracer: `clock timezone` is there; do not count on `clock summer-time` (46.8).
- **I want to include the date, time, and time zone in the logs.** Mode: `(config)#`. → [46.5](../lezioni/L46_syslog_ntp.md#l46_5)
  - Syntax: `service timestamps log datetime msec localtime show-timezone`
  - Example: `service timestamps log datetime msec localtime show-timezone`
  - Check: `show logging`
- **I want to synchronize the clock.** Mode: `(config)#`. → [46.6](../lezioni/L46_syslog_ntp.md#l46_6)
  - Syntax: `ntp server ADDRESS`
  - Example: `ntp server 203.0.113.123 prefer`
  - Check: `show ntp associations` · `show ntp status`
  - Packet Tracer: it works on routers; on the 2960 it may be missing before version 9.2, in which case use `clock set` (46.8).
- **I want to let a management program read the device with SNMPv2c.** Mode: `(config)#`. → [47.5](../lezioni/L47_snmp.md#l47_5)
  - Syntax: `snmp-server community WORD RO ACL`
  - Example: `snmp-server community Example-Only-Lab-7 RO 10`
  - Check: a test read from the management program; `show running-config | include snmp-server`
  - Packet Tracer: it does not accept the ACL number after `RO` (47.8).
  - **Watch out:** the community string travels in plaintext: always use an ACL, and never `RW`. If you can, choose SNMPv3.
- **I want to use encrypted SNMPv3.** Mode: `(config)#`. → [47.6](../lezioni/L47_snmp.md#l47_6)
  - Syntax: `snmp-server view NAME iso included` · `snmp-server group GROUP v3 priv read VIEW access ACL` · `snmp-server user USER GROUP v3 auth sha KEY priv aes 128 KEY`
  - Example: `snmp-server view ALL iso included` · `snmp-server group MGMT v3 priv read ALL access 10` · `snmp-server user panel MGMT v3 auth sha Example-Only-Lab-8 priv aes 128 Example-Only-Lab-9`
  - Check: `show snmp user` (users do not normally appear in `show running-config`: on another device you must create them again by hand)
  - Packet Tracer: only from version 9.2 (47.8).
- **I want to copy the configuration to a server.** Mode: `#`. → [48.4](../lezioni/L48_configurazioni_software.md#l48_4)
  - Syntax: `copy running-config scp://USER@SERVER/FILE` · `copy running-config sftp:` (for `sftp:`, first enter this in `(config)#`: `ip ssh source-interface INTERFACE`)
  - Example: `copy running-config scp://backup@192.168.10.234/r1-garage-2027-07-16.cfg`
  - Check: the file on the server, opened and read all the way to `end`
  - **Watch out:** do not write the password in the URL: let the router ask for it.
- **I want to restore the saved configuration on a new, empty router.** Mode: `#`. → [48.4](../lezioni/L48_configurazioni_software.md#l48_4)
  - Syntax: `copy scp://USER@SERVER/FILE startup-config` · `reload`
  - Example: `copy scp://backup@192.168.10.234/r1-garage-2027-07-16.cfg startup-config` · `reload`
  - Check: `show startup-config` before reloading, `show ip interface brief` after
  - **Watch out:** answer **no** to the `Save?` question, or you will overwrite the file you have just copied. Then generate the SSH keys again, re-create the SNMPv3 users that have authentication (the file does not normally contain them), and turn on the interfaces.
- **I want to keep past versions of the configuration on the device.** Mode: `(config)#`, then `(config-archive)#`. → [48.5](../lezioni/L48_configurazioni_software.md#l48_5)
  - Syntax: `mkdir flash:FOLDER` (from `#`) · `archive` · `path flash:FOLDER/$h` · `maximum N` · `write-memory`
  - Example: `mkdir flash:archive` · `archive` · `path flash:archive/$h` · `maximum 10` · `write-memory`
  - Check: `show archive`
  - Packet Tracer has neither `archive` nor `configure replace` (Lesson 67).
- **I want to replace the whole running configuration.** Mode: `#`. → [48.5](../lezioni/L48_configurazioni_software.md#l48_5)
  - Syntax: `show archive config differences flash:FILE` · `configure replace flash:FILE`
  - Example: `configure replace flash:archive/R2-GARAGE-Jul-16-15-44-31.207-CEST-0`
  - Check: `show archive config differences flash:FILE` again: no differences
  - Packet Tracer has neither `archive` nor `configure replace` (Lesson 67).
  - **Watch out:** it also removes the lines that are not in the file. Read the differences first, and work from the console if you can.
- **I want to have a safety net while I work remotely.** Mode: `#`. → [48.5](../lezioni/L48_configurazioni_software.md#l48_5)
  - Syntax: `reload in MINUTES` · `reload cancel`
  - Example: `reload in 15`
  - Check: once the work is done and everything is fine: `reload cancel`
  - **Watch out:** if IOS asks you to save, answer **no**: that way, the reload takes you back to the earlier configuration. If all goes well, remember to enter `reload cancel`, and then save.
- **I want to copy a new image to the device.** Mode: `#`. → [48.6](../lezioni/L48_configurazioni_software.md#l48_6)
  - Syntax: `dir flash:` · `copy scp: flash:`
  - Example: `dir flash:` · `copy scp: flash:`
  - Check: `dir flash:` shows the file with the right size
  - **Watch out:** check the free space first, and do not delete the image in use.
- **I want to check that the image is intact.** Mode: `#`. → [48.6](../lezioni/L48_configurazioni_software.md#l48_6)
  - Syntax: `verify /md5 flash:FILE HASH`
  - Example: `verify /md5 flash:c1100-universalk9.17.12.04.SPA.bin 94a93e0a15dcb95e0929b9d489ec7dbe`
  - Check: `Verified`
  - The hash above is only an example: for a real image, use the one that Cisco publishes for your file.
- **I want to choose the boot image.** Mode: `(config)#`. → [48.6](../lezioni/L48_configurazioni_software.md#l48_6)
  - Syntax: `no boot system` · `boot system flash:NEW` · `boot system flash:OLD`
  - Example: `no boot system` · `boot system flash:c1100-universalk9.17.12.04.SPA.bin` · `boot system flash:c1100-universalk9.17.09.04a.SPA.bin`
  - Check: save, then `show bootvar`
  - Packet Tracer: on the 2960, try `boot system flash NAME`, with the space; if it is rejected, use `boot system NAME` (48.8).
  - **Watch out:** check the hash of the file first, and keep the old image as a fallback: a wrong name can prevent the device from booting.

<a id="c_sicurezza"></a>

## AAA, ACLs, and ports

- **I want to turn on AAA with a server and a local fallback.** Mode: `(config)#`. → [54.6](../lezioni/L54_aaa.md#l54_6)
  - Syntax: `aaa new-model` · `aaa authentication login default group GROUP local`
  - Example: `aaa new-model` · `aaa authentication login default group MGMT-TACACS local`
  - Check: a real login from a second session; before that, if your version accepts it, `test aaa group MGMT-TACACS consultant Example-Only-Lab-7 legacy` (Cisco's documentation is not consistent about using it with TACACS+)
  - **Watch out:** create a local user first, define the server, and keep your current session open: `aaa new-model` changes the way you log in immediately.
- **I want to define the TACACS+ server.** Mode: `(config)#`, then the submodes. → [54.6](../lezioni/L54_aaa.md#l54_6)
  - Syntax: `tacacs server NAME` · `address ipv4 ADDRESS` · `key KEY` · `aaa group server tacacs+ GROUP` · `server name NAME`
  - Example: `tacacs server SRV-MGMT` · `address ipv4 192.168.10.234` · `key Example-Key-Lab-2` · `aaa group server tacacs+ MGMT-TACACS` · `server name SRV-MGMT`
  - Check: `show tacacs`
  - Packet Tracer: before version 9.2, the command is `tacacs-server host ADDRESS key KEY`, on routers (54.8).
- **I want to define a RADIUS server.** Mode: `(config)#`, then the submodes. → [54.6](../lezioni/L54_aaa.md#l54_6)
  - Syntax: `radius server NAME` · `address ipv4 ADDRESS auth-port 1812 acct-port 1813` · `key KEY` · `aaa group server radius GROUP` · `server name NAME`
  - Example: `radius server SRV-MGMT-R` · `address ipv4 192.168.10.234 auth-port 1812 acct-port 1813` · `key Example-Key-Lab-3` · `aaa group server radius MGMT-RADIUS` · `server name SRV-MGMT-R`
  - Check: `test aaa group MGMT-RADIUS USER PASSWORD legacy`
  - Packet Tracer: before version 9.2, the command is `radius-server host ADDRESS auth-port PORT key KEY`, on routers, with the same port that the AAA server uses, for example the old 1645 (54.8).
- **I want to keep the console independent of the server.** Mode: `(config)#`, then `(config-line)#`. → [54.7](../lezioni/L54_aaa.md#l54_7)
  - Syntax: `aaa authentication login LIST local` · `login authentication LIST`
  - Example: `aaa authentication login CONSOLE local` · `line console 0` · `login authentication CONSOLE`
  - Check: a console login with the server turned off
- **I want to block a source (standard ACL).** Mode: `(config)#`, then `(config-std-nacl)#`. → [55.4](../lezioni/L55_acl_standard.md#l55_4)
  - Syntax: `ip access-list standard NAME` · `deny NETWORK WILDCARD` · `permit any`
  - Example: `ip access-list standard TEST` · `deny 192.168.10.192 0.0.0.15` · `permit any`
  - Check: `show access-lists TEST`
- **I want to filter by protocol and port (extended ACL).** Mode: `(config)#`, then `(config-ext-nacl)#`. → [56.4](../lezioni/L56_acl_estese.md#l56_4)
  - Syntax: `ip access-list extended NAME` · `permit PROTOCOL SOURCE DESTINATION eq PORT`
  - Example: `ip access-list extended STOREROOM-IN` · `permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443`
  - Check: `show access-lists STOREROOM-IN`
  - **Watch out:** there is an implicit `deny` at the end: everything you do not permit is dropped.
- **I want to write a numbered extended ACL.** Mode: `(config)#`. → [56.4](../lezioni/L56_acl_estese.md#l56_4)
  - Syntax: `access-list NUMBER permit PROTOCOL SOURCE DESTINATION eq PORT`
  - Example: `access-list 110 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443`
  - Check: `show access-lists 110`
  - **Watch out:** `no access-list 110` deletes the whole ACL, not one entry.
- **I want to apply an ACL to an interface.** Mode: `(config-if)#`. → [55.5](../lezioni/L55_acl_standard.md#l55_5), [56.5](../lezioni/L56_acl_estese.md#l56_5)
  - Syntax: `ip access-group NAME in` · `ip access-group NAME out`
  - Example: `ip access-group STOREROOM-IN in`
  - Check: `show ip interface INTERFACE` (it tells you where the ACL is applied and in which direction)
  - **Watch out:** if you are working remotely, check that the ACL permits your own session before you apply it.
- **I want to insert or remove an entry.** Mode: `ip access-list extended NAME`, that is, `(config-ext-nacl)#`. → [56.4](../lezioni/L56_acl_estese.md#l56_4), [55.7](../lezioni/L55_acl_standard.md#l55_7)
  - Syntax: `NUMBER permit …` · `no NUMBER`
  - Example: `15 permit icmp 192.168.10.192 0.0.0.15 host 192.168.10.170 echo`
  - Check: `show access-lists STOREROOM-IN`
- **I want to filter IPv6.** Mode: `(config)#`, `(config-ipv6-acl)#`, then `(config-if)#`. → [56.8](../lezioni/L56_acl_estese.md#l56_8)
  - Syntax: `ipv6 access-list NAME` · `permit PROTOCOL SOURCE DESTINATION eq PORT` · `ipv6 traffic-filter NAME in`
  - Example: `ipv6 access-list STOREROOM-IN-V6` · `permit tcp 2001:db8:4f2a:1030::/64 host 2001:db8:4f2a:1010::10 eq 443` · `deny ipv6 2001:db8:4f2a:1030::/64 2001:db8:4f2a:1010::/64` · `permit ipv6 any any` · `ipv6 traffic-filter STOREROOM-IN-V6 in`
  - Check: `show ipv6 access-list`
  - **Watch out:** if you write `deny ipv6 any any` at the end, put `permit icmp any any nd-na` and `permit icmp any any nd-ns` before it: without them, Neighbor Discovery breaks. The two implicit permits that usually save it do not exist on all platforms.
- **I want to limit the MAC addresses on a port.** Mode: `(config-if)#`. → [57.3](../lezioni/L57_port_security.md#l57_3)
  - Syntax: `switchport mode access` · `switchport port-security maximum N` · `switchport port-security mac-address sticky` · `switchport port-security violation MODE` · `switchport port-security`
  - Example: `switchport mode access` · `switchport port-security maximum 1` · `switchport port-security mac-address sticky` · `switchport port-security violation shutdown` · `switchport port-security`
  - Check: `show port-security interface GigabitEthernet1/0/7`
  - **Watch out:** with `violation shutdown`, a second device shuts down the port. For a phone with a PC behind it, you need a higher maximum.
- **I want to put a ceiling on broadcast traffic.** Mode: `(config-if)#`. → [57.7](../lezioni/L57_port_security.md#l57_7)
  - Syntax: `storm-control broadcast level RISING FALLING` · `storm-control action trap`
  - Example: `storm-control broadcast level 5.00 3.00` · `storm-control action trap`
  - Check: `show storm-control GigabitEthernet1/0/7 broadcast`
  - Packet Tracer: on the 2960, only `storm-control broadcast level N`, with one threshold and no actions; check with `show storm-control broadcast` (57.8).
- **I want to stop rogue DHCP servers.** Mode: `(config-if)#` and `(config)#`. → [58.3](../lezioni/L58_snooping_dai.md#l58_3)
  - Syntax: `interface PORT` · `ip dhcp snooping trust` · `ip dhcp snooping vlan LIST` · `ip dhcp snooping`
  - Example: `interface GigabitEthernet1/0/23` · `ip dhcp snooping trust` · `ip dhcp snooping vlan 10` · `ip dhcp snooping`
  - Check: `show ip dhcp snooping` · `show ip dhcp snooping binding`
  - **Watch out:** first trust the ports toward the DHCP server and the trunks where the replies arrive, or nobody will get an address anymore.
- **I want to remove option 82.** Mode: `(config)#`. → [58.5](../lezioni/L58_snooping_dai.md#l58_5)
  - Syntax: `no ip dhcp snooping information option`
  - Example: `no ip dhcp snooping information option`
  - Check: `show ip dhcp snooping`, and the clients get their addresses
- **I want to inspect ARP messages (DAI).** Mode: `(config-if)#`, then `(config)#`. → [58.6](../lezioni/L58_snooping_dai.md#l58_6)
  - Syntax: `interface PORT` · `ip arp inspection trust` · `ip arp inspection vlan LIST`
  - Example: `interface Port-channel1` · `ip arp inspection trust` · `ip arp inspection vlan 10,20,30,50`
  - Check: `show ip arp inspection statistics vlan 10`
  - Packet Tracer accepts the commands, but it may not drop the fake ARP messages (58.8).
  - **Watch out:** first turn on snooping and wait for the binding table to fill up, prepare the ARP ACLs for the fixed addresses, and trust the trunks. If you do it the other way around, you cut off the PCs.
- **I want to allow a fixed address with DAI.** Mode: `(config-arp-nacl)#`, then `(config)#`. → [58.6](../lezioni/L58_snooping_dai.md#l58_6)
  - Syntax: `arp access-list NAME` · `permit ip host IP mac host MAC` · `ip arp inspection filter NAME vlan ID`
  - Example: `arp access-list STATIC-OFFICE` · `permit ip host 192.168.10.171 mac host a45e.600b.3c9f` · `ip arp inspection filter STATIC-OFFICE vlan 10`
  - Check: `show ip arp inspection vlan 10`
  - Packet Tracer does not have ARP ACLs (58.6).
- **I want to drop fake IPv6 router advertisements.** Mode: `(config)#`, `(config-nd-raguard)#`, then `(config-if)#`. → [58.7](../lezioni/L58_snooping_dai.md#l58_7)
  - Syntax: `ipv6 nd raguard policy NAME` · `device-role host` · `ipv6 nd raguard attach-policy NAME`
  - Example: `ipv6 nd raguard policy PORTS-HOST` · `device-role host` · `ipv6 nd raguard attach-policy PORTS-HOST`
  - Check: `show ipv6 nd raguard policy PORTS-HOST`
  - Packet Tracer does not have RA guard on the 2960; from version 9.2, the C9200L has it (58.7).
  - **Watch out:** do not apply this policy to the port toward the router: its advertisements would be dropped.
- **I want to see whether the IPsec tunnel is up.** Mode: `#`. → [59.6](../lezioni/L59_vpn_ipsec.md#l59_6)
  - Syntax: `show crypto ikev2 sa` · `show crypto ipsec sa`
  - Example: `show crypto ikev2 sa`
  - Check: `READY`; the counters increase
  - Packet Tracer has neither IKEv2 nor VTI interfaces (59.8).

<a id="c_diagnosi"></a>

## Capturing traffic

- **I want to copy the traffic of one port to another (SPAN).** Mode: `(config)#`. → [65.6](../lezioni/L65_troubleshooting.md#l65_6)
  - Syntax: `monitor session N source interface PORT both` · `monitor session N destination interface PORT`
  - Example: `monitor session 1 source interface FastEthernet0/6 both` · `monitor session 1 destination interface FastEthernet0/12`
  - Check: `show monitor session 1`
  - Packet Tracer: version 9.2 has it on the 2960; look at the copies with a *Sniffer*. If `both` is rejected, leave it out (65.9).
  - **Watch out:** the destination port stops working as a normal port. When you finish, remove the session with `no monitor session 1`. Capture traffic only with permission from whoever manages the network.
- **I want to find out who changed the configuration, and when.** Mode: `#`. → [65.4](../lezioni/L65_troubleshooting.md#l65_4), [46.2](../lezioni/L46_syslog_ntp.md#l46_2)
  - Syntax: `show logging | include CONFIG_I`
  - Example: `show logging | include CONFIG_I|UPDOWN|ADJCHG`
  - Check: read the output

<a id="c_oltre"></a>

## Beyond the exam: multi-area OSPF, BGP, and QoS

- **I want to summarize the networks of an area (on the ABR).** Mode: `(config-router)#`. → [69.6](../lezioni/L69_ospf_multiarea.md#l69_6)
  - Syntax: `area AREA range NETWORK MASK`
  - Example: `area 1 range 172.16.0.0 255.255.252.0`
  - Check: `show ip route ospf` on a router in another area (`O IA` line)
  - In Packet Tracer, `area … range` may be missing or only partly work (69.9).
- **I want to see the LSAs.** Mode: `#`. → [69.4](../lezioni/L69_ospf_multiarea.md#l69_4)
  - Syntax: `show ip ospf database`
  - Example: `show ip ospf database`
  - Check: read the output
- **I want to open a BGP session.** Mode: `(config)#`, then `(config-router)#`. → [70.6](../lezioni/L70_bgp.md#l70_6)
  - Syntax: `router bgp ASN` · `neighbor IP remote-as ASN`
  - Example: `router bgp 64496` · `neighbor 198.51.100.38 remote-as 64500`
  - Check: `show ip bgp summary`
- **I want to advertise my prefix.** Mode: `(config-router)#`. → [70.6](../lezioni/L70_bgp.md#l70_6)
  - Syntax: `network NETWORK mask MASK`
  - Example: `network 192.0.2.0 mask 255.255.255.0`
  - Check: `show ip bgp`
  - **Watch out:** `network` works only if the routing table contains that network with the same mask.
- **I want to keep other networks' traffic from passing through mine.** Mode: `(config)#`, then `(config-router)#`. → [70.8](../lezioni/L70_bgp.md#l70_8)
  - Syntax: `ip prefix-list NAME seq N permit PREFIX` · `neighbor IP prefix-list NAME out` (toward **every** provider); then, from `#`, `clear ip bgp * soft out`
  - Example: `ip prefix-list OURS-ONLY seq 5 permit 192.0.2.0/24` · `neighbor 198.51.100.38 prefix-list OURS-ONLY out` · `neighbor 198.51.100.202 prefix-list OURS-ONLY out`; then, from `#`, `clear ip bgp * soft out`
  - Check: `show ip bgp neighbors 198.51.100.202 advertised-routes`
  - Most versions of Packet Tracer do not have `neighbor … prefix-list` (Lesson 70).
  - **Watch out:** always include `soft out`: `clear ip bgp *` on its own closes all the sessions.
- **I want to recognize a type of traffic.** Mode: `(config)#`, then `(config-cmap)#`. → [71.8](../lezioni/L71_qos.md#l71_8)
  - Syntax: `class-map match-any NAME` · `match dscp VALUE`
  - Example: `class-map match-any VOICE` · `match dscp ef`
  - Check: `show class-map`
  - Packet Tracer: `match ip dscp ef`, one value per line (71.10).
- **I want to give priority to voice.** Mode: `(config)#`, `(config-pmap)#`, then `(config-pmap-c)#`. → [71.8](../lezioni/L71_qos.md#l71_8)
  - Syntax: `policy-map NAME` · `class CLASS` · `priority percent N`
  - Example: `policy-map QUEUES-WAN` · `class VOICE` · `priority percent 10`
  - Check: `show policy-map QUEUES-WAN`
- **I want to apply the policy to outgoing traffic.** Mode: `(config)#`, `(config-pmap-c)#`, then `(config-if)#`. → [71.8](../lezioni/L71_qos.md#l71_8)
  - Syntax: `policy-map OUTER` · `class class-default` · `shape average BITS-PER-SECOND` · `service-policy INNER` · `service-policy output OUTER`
  - Example: `policy-map WAN-OUT` · `class class-default` · `shape average 19000000` · `service-policy QUEUES-WAN` · `interface GigabitEthernet0/0/0` · `service-policy output WAN-OUT`
  - Check: `show policy-map interface GigabitEthernet0/0/0 output`
- **I want to make devices authenticate before they use a port (802.1X).** Mode: `(config)#`, then `(config-if)#`. → [73.4](../lezioni/L73_sicurezza_avanzata.md#l73_4), [73.5](../lezioni/L73_sicurezza_avanzata.md#l73_5)
  - Syntax: global: `aaa new-model` · RADIUS server and group · `aaa authentication dot1x default group GROUP` · `aaa authorization network default group GROUP` · `dot1x system-auth-control`; on the port: `switchport mode access` · `authentication open` · `mab` · `dot1x pae authenticator` · `authentication port-control auto`
  - Example: `aaa authentication dot1x default group PORT-ACCESS` · `aaa authorization network default group PORT-ACCESS` · `dot1x system-auth-control` · `interface GigabitEthernet1/0/1` · `switchport mode access` · `authentication open` · `mab` · `dot1x pae authenticator` · `authentication port-control auto`
  - Check: `show authentication sessions interface GigabitEthernet1/0/1 details`
  - Packet Tracer: 802.1X is only partly supported, without MAB: try it on a real switch (73.5).
  - **Watch out:** start with a single port and with `authentication open`, which observes without blocking devices that fail to authenticate; remove it when the results are right. Do not use port security on the same port.
- **I want to count who is using the bandwidth (Flexible NetFlow).** Mode: `(config)#`, then the submodes. → [75.3](../lezioni/L75_osservare.md#l75_3), [75.4](../lezioni/L75_osservare.md#l75_4)
  - Syntax: `flow record NAME` · `match …` · `collect …` · `flow exporter NAME` · `destination COLLECTOR` · `flow monitor NAME` · `record NAME` · `exporter NAME` · `ip flow monitor NAME input`
  - Example: `flow record CONVERSATIONS` · `match ipv4 source address` · `match ipv4 destination address` · `match ipv4 protocol` · `match transport source-port` · `match transport destination-port` · `match interface input` · `collect counter bytes long` · `collect counter packets long` · `collect timestamp absolute first` · `collect timestamp absolute last` · `flow exporter TO-SRV` · `destination 192.168.10.234` · `source GigabitEthernet0/0/1.99` · `transport udp 2055` · `flow monitor TOP-USERS` · `record CONVERSATIONS` · `exporter TO-SRV` · `interface GigabitEthernet0/0/1.10` · `ip flow monitor TOP-USERS input`
  - Check: `show flow monitor TOP-USERS cache sort highest counter bytes long top 5`; if your version does not accept `sort`, `show flow monitor TOP-USERS cache`
  - Not all Packet Tracer models support Flexible NetFlow: if yours does not, use the classic form (75.8).
- **I want to use the classic form of NetFlow.** Mode: `(config-if)#`, then `(config)#`. → [75.8](../lezioni/L75_osservare.md#l75_8)
  - Syntax: `ip flow ingress` · `ip flow-export destination COLLECTOR PORT` · `ip flow-export version 9`
  - Example: `ip flow ingress` · `ip flow-export destination 192.168.10.180 9996` · `ip flow-export version 9`
  - Check: the collector receives the records

---

[← Appendix B · Reference tables](B_tavole.md) · [Contents](../README.md#contents) · [Appendix D · The CCNA v2.0 exam objectives →](D_obiettivi.md)
