<a id="e"></a>

# Appendix E · From symptom to cause

Here you start from **what you see**: “the PC has 169.254…”, “the trunk is up but one VLAN does not get through”. The symptoms follow the same order as the checklist in [23.6](../lezioni/L23_client.md#l23_6) and the method in [65.2](../lezioni/L65_troubleshooting.md#l65_2): **from the client toward the network**, from the computer to the cable, from the switch to the router, and on to the services. For each symptom you will find the first check to make, a command that does it, the possible causes in order of probability, and the section where the case is explained (**43.7** means Lesson 43, section 7).

There are 94 symptoms. One piece of advice applies to all of them: change **one** thing at a time and check the result. Do not start with a restart, because a restart wipes the logs and the counters, that is, the evidence ([65.2](../lezioni/L65_troubleshooting.md#l65_2)). The commands for PCs are Windows commands, unless stated otherwise; the macOS and Linux equivalents are in [23.5](../lezioni/L23_client.md#l23_5) and [52.3](../lezioni/L52_client_non_connessi.md#l52_3). For the syntax of the IOS commands, use [Appendix C](C_comandi.md#c).

**The sections:** [On the computer](#e_client) · [Wi-Fi](#e_wifi) · [Cable, port, and switch](#e_porta) · [VLANs, trunks, Spanning Tree, EtherChannel](#e_vlan) · [Layer 2 security](#e_l2sic) · [Addresses and routing](#e_ip) · [OSPF and the redundant gateway](#e_ospf) · [DHCP, DNS, NAT, and ACLs](#e_servizi) · [Access, logs, time, backups](#e_gestione) · [VPNs, tunnels, and topics beyond the exam](#e_oltre)

<a id="e_client"></a>

## On the computer

**1. “Nothing works”: you do not even know where to start**

- First check: Define the problem: who is affected, since when, all the time or on and off, and what **does work**. Then choose an approach: bottom-up, top-down, or divide and conquer (you start in the middle, with a ping).
- Command: `ipconfig /all`
- Possible causes: too many suspects at once: you need a method, one test at a time.
- Where to study it: [65.2](../lezioni/L65_troubleshooting.md#l65_2), [65.3](../lezioni/L65_troubleshooting.md#l65_3), [23.6](../lezioni/L23_client.md#l23_6)

**2. The PC has a `169.254.x.x` address**

- First check: The client got no answer from DHCP: look first at the port and its VLAN, then at the server.
- Command: `ipconfig /all`
- Possible causes: port in the wrong VLAN; bad contact in the cable; DHCP server down or out of free addresses; missing relay (`ip helper-address`); snooping that drops the replies.
- Where to study it: [14.4](../lezioni/L14_indirizzi_speciali.md#l14_4), [52.2](../lezioni/L52_client_non_connessi.md#l52_2), [52.4](../lezioni/L52_client_non_connessi.md#l52_4), [43.6](../lezioni/L43_dhcpv4.md#l43_6)

**3. On Linux, the PC has no IPv4 address at all**

- First check: This is the same case as `169.254`: Linux often does not give itself the fallback address.
- Command: `ip addr`
- Possible causes: as above: the port's VLAN, DHCP server down or out of free addresses.
- Where to study it: [52.2](../lezioni/L52_client_non_connessi.md#l52_2), [23.4](../lezioni/L23_client.md#l23_4)

**4. Windows warns you about an address conflict, or the address is marked “Duplicate”**

- First check: Another device is using the same address: find out which one has that MAC address.
- Command: `arp -a`
- Possible causes: static address inside the DHCP range; two identical static addresses.
- Where to study it: [23.6](../lezioni/L23_client.md#l23_6), [20.6](../lezioni/L20_arp.md#l20_6), [23.2](../lezioni/L23_client.md#l23_2)

**5. The PC talks to its neighbors but cannot get out of its own network**

- First check: Check the gateway: it must be an address on the PC's **own** network, and it must reply to ping.
- Command: `ipconfig`, then `ping` the gateway's address
- Possible causes: wrong or missing gateway; wrong mask; gateway turned off.
- Where to study it: [23.6](../lezioni/L23_client.md#l23_6), [13.5](../lezioni/L13_ipv4.md#l13_5)

**6. The PC reaches only some of the machines on its network**

- First check: Compare the PC's mask with the correct mask for the network.
- Command: `ipconfig`
- Possible causes: wrong mask: the PC thinks that nearby machines are remote, or that remote ones are local.
- Where to study it: [23.6](../lezioni/L23_client.md#l23_6), [15.3](../lezioni/L15_subnetting_1.md#l15_3)

**7. Pings to IP addresses work, names do not**

- First check: It is DNS: look at which server the client uses and whether it answers.
- Command: `nslookup www.rossisgarage.example`
- Possible causes: DNS server wrong or unreachable; DNS server entered by hand, which overrides the one from DHCP.
- Where to study it: [21.3](../lezioni/L21_icmp_ping_traceroute.md#l21_3), [44.6](../lezioni/L44_dns.md#l44_6), [52.2](../lezioni/L52_client_non_connessi.md#l52_2)

**8. `Ping request could not find host …` when you ping**

- First check: The name was not translated into an address, so no ping has been sent to the destination yet.
- Command: `nslookup www.rossisgarage.example`
- Possible causes: DNS server wrong, down, or unreachable; misspelled name.
- Where to study it: [21.3](../lezioni/L21_icmp_ping_traceroute.md#l21_3), [44.6](../lezioni/L44_dns.md#l44_6)

**9. The Mac does not open websites, but the phone on the same network does**

- First check: Compare the DNS servers of the two: the phone gets everything from DHCP.
- Command: `networksetup -getdnsservers Wi-Fi`
- Possible causes: DNS server set by hand on the Mac, valid on a different network.
- Where to study it: [65.8](../lezioni/L65_troubleshooting.md#l65_8), [23.5](../lezioni/L23_client.md#l23_5)

**10. The gateway or the DNS server you received is not the one for your network**

- First check: Read the “DHCP Server” line: is it the right one?
- Command: `ipconfig /all`
- Possible causes: rogue DHCP server, for example a home router connected through one of its LAN ports; misconfigured pool; port in the VLAN of another network.
- Where to study it: [58.2](../lezioni/L58_snooping_dai.md#l58_2), [58.3](../lezioni/L58_snooping_dai.md#l58_3), [52.2](../lezioni/L52_client_non_connessi.md#l52_2)

**11. Pings work, the website does not**

- First check: Look at the TCP connection opening in a capture: if there is an answer, the problem is above the network.
- Command: in Wireshark, the filter `tcp.flags.syn == 1 || tcp.flags.reset == 1` (it shows the SYNs, the SYN-ACK replies, and the RST refusals)
- Possible causes: closed port or a firewall that refuses the connection (`RST`); packets dropped by an ACL or somewhere along the path (repeated SYNs, often with an ICMP “destination unreachable” message if the ACL of a Cisco router is dropping them); application, certificate, or credentials (the connection opens successfully).
- Where to study it: [65.6](../lezioni/L65_troubleshooting.md#l65_6)

**12. `Request timed out.` when you ping**

- First check: No reply: try the gateway first, then farther and farther away, and find the first point that does not reply.
- Command: `ping 192.168.10.161` (your gateway), then `ping 1.1.1.1`
- Possible causes: destination turned off; broken path; missing return route; ICMP blocked by a firewall.
- Where to study it: [21.3](../lezioni/L21_icmp_ping_traceroute.md#l21_3), [2.5](../lezioni/L02_il_tuo_laboratorio.md#l02_5)

**13. `Destination host unreachable` when you ping**

- First check: Look at **who** is replying: your own PC or a router.
- Command: `ping 203.0.113.120` (read “Reply from …”)
- Possible causes: your PC is replying: usually nobody answered its ARP request (for the destination, if the destination is on your network; for the gateway, if the destination is outside it); a router is replying: it cannot reach the destination, usually because it has no route.
- Where to study it: [21.3](../lezioni/L21_icmp_ping_traceroute.md#l21_3)

**14. `tracert` stops with a row of asterisks**

- First check: The last router that replies marks the end of the healthy part of the path: look at the next router and at the return path.
- Command: `tracert 203.0.113.120`
- Possible causes: the router after the last one that replies is down or has no return route to you; a filter along the path; routers or a destination that do not reply by design. If a router is missing the forward route, it usually tells you so: you see a destination unreachable message, not asterisks.
- Where to study it: [21.4](../lezioni/L21_icmp_ping_traceroute.md#l21_4), [65.5](../lezioni/L65_troubleshooting.md#l65_5)

**15. IPv4 works but IPv6 does not (or the other way around)**

- First check: The two paths are separate: check the addresses, the gateway (for IPv6 too), and the routes for each of them.
- Command: `ipconfig /all`
- Possible causes: missing `ipv6 unicast-routing`; missing IPv6 route; no IPv6 gateway; a filter on only one of the two.
- Where to study it: [23.7](../lezioni/L23_client.md#l23_7), [38.6](../lezioni/L38_statiche_ipv6.md#l38_6), [35.6](../lezioni/L35_primo_router.md#l35_6)

<a id="e_wifi"></a>

## Wi-Fi

**16. The network name (SSID) does not appear**

- First check: Move closer to the AP and check which bands the device supports.
- Command: `netsh wlan show networks mode=bssid`
- Possible causes: too far away; band or channel not supported; AP turned off; hidden SSID.
- Where to study it: [52.2](../lezioni/L52_client_non_connessi.md#l52_2), [52.3](../lezioni/L52_client_non_connessi.md#l52_3)

**17. The network appears but asks for the password again, or gives an error**

- First check: Check the security type and the account, not the signal.
- Command: `netsh wlan show interfaces`
- Possible causes: password changed; WPA3 not supported by the device; disabled account; RADIUS server unreachable.
- Where to study it: [52.2](../lezioni/L52_client_non_connessi.md#l52_2), [52.5](../lezioni/L52_client_non_connessi.md#l52_5)

**18. Connected, but slow and choppy**

- First check: Read the RSSI and the SNR: for voice and video you need an RSSI of at least −67 dBm and an SNR of at least 25 dB.
- Command: `netsh wlan show interfaces` (on Windows, the signal is usually a percentage; only some recent versions also show the RSSI in dBm, and noise is not shown). For RSSI and noise: on a Mac, **Option**-click the Wi-Fi icon; otherwise, look on the AP or on the controller.
- Possible causes: weak signal; noise; crowded or overlapping channel (at 2.4 GHz, use 1, 6, 11).
- Where to study it: [49.4](../lezioni/L49_wifi_radio.md#l49_4), [49.5](../lezioni/L49_wifi_radio.md#l49_5), [52.2](../lezioni/L52_client_non_connessi.md#l52_2)

**19. Connected to Wi-Fi, the Internet works, internal resources do not**

- First check: Check which SSID the client is connected to: a different SSID means a different VLAN.
- Command: `netsh wlan show interfaces`
- Possible causes: connected to the guest network instead of the company one.
- Where to study it: [52.6](../lezioni/L52_client_non_connessi.md#l52_6)

**20. The new tablet does not get an address, the others do**

- First check: Look at how many addresses are left in that network's pool.
- Command: `show ip dhcp pool`
- Possible causes: pool exhausted, for example by personal phones that joined the wrong network.
- Where to study it: [65.8](../lezioni/L65_troubleshooting.md#l65_8), [43.6](../lezioni/L43_dhcpv4.md#l43_6)

**21. An AP does not join the controller, or its clients cannot get out**

- First check: Check that the AP has power, has an address in the management VLAN, and can reach the controller. Then look at its mode and at the switch port.
- Command: `show interfaces status`, then `show interfaces trunk`
- Possible causes: AP with no address or in the wrong VLAN; controller address not found (DHCP, DNS); UDP 5246 and 5247 blocked; FlexConnect AP on an access port when the data leaves locally on several VLANs; client VLAN missing from the controller's trunk.
- Where to study it: [50.3](../lezioni/L50_architetture_wireless.md#l50_3), [50.4](../lezioni/L50_architetture_wireless.md#l50_4), [50.6](../lezioni/L50_architetture_wireless.md#l50_6)

<a id="e_porta"></a>

## Cable, port, and switch

**22. The port light is off (`notconnect`)**

- First check: Check the cable, the device at the other end, and any settings entered by hand.
- Command: `show interfaces status`
- Possible causes: cable unplugged or broken; device turned off; different speeds set by hand; wrong cable without Auto-MDIX; on fiber, different modules or fibers not crossed.
- Where to study it: [26.7](../lezioni/L26_interfacce.md#l26_7), [26.3](../lezioni/L26_interfacce.md#l26_3)

**23. The port is `disabled`**

- First check: Someone turned it off: look at the configuration.
- Command: `show interfaces status`
- Possible causes: `shutdown` in the configuration; unused port, shut down on purpose.
- Where to study it: [26.3](../lezioni/L26_interfacce.md#l26_3), [29.8](../lezioni/L29_bordo_rete.md#l29_8)

**24. The port is `err-disabled`**

- First check: Read in the log which protection turned it off, remove the cause, and only then turn it back on.
- Command: `show interfaces status err-disabled` (in Packet Tracer, `show interfaces status`)
- Possible causes: BPDU guard (someone plugged in a switch); port security violation; storm control.
- Where to study it: [31.6](../lezioni/L31_rapid_pvst.md#l31_6), [57.5](../lezioni/L57_port_security.md#l57_5), [46.2](../lezioni/L46_syslog_ntp.md#l46_2)

**25. A Gigabit port runs at 100 Mbit/s (`a-100`)**

- First check: One pair is not working: check the cable and the connectors.
- Command: `show interfaces status`
- Possible causes: damaged pair; cable with only two pairs; badly fitted connector.
- Where to study it: [26.7](../lezioni/L26_interfacce.md#l26_7), [9.4](../lezioni/L09_rame.md#l09_4)

**26. CRC and input errors keep increasing, with the correct duplex**

- First check: Clear the counters and see whether they still increase; try swapping the cable.
- Command: `show interfaces FastEthernet0/3`
- Possible causes: crushed cable or cable of an unsuitable category; faulty connector; interference; cable longer than 100 m; on fiber, a dirty connector.
- Where to study it: [26.5](../lezioni/L26_interfacce.md#l26_5), [26.7](../lezioni/L26_interfacce.md#l26_7), [65.7](../lezioni/L65_troubleshooting.md#l65_7)

**27. Runts and CRC errors on one side, *late collisions* on the other**

- First check: Compare the speed and duplex of the two ends: they must be the same.
- Command: `show interfaces status`
- Possible causes: duplex mismatch: one side set by hand to full, the other on auto, which falls back to half.
- Where to study it: [26.6](../lezioni/L26_interfacce.md#l26_6)

**28. The fiber is connected but the link does not come up, or it has errors**

- First check: Read the received power from the module.
- Command: `show interfaces transceiver`
- Possible causes: different types of module at the two ends; fibers swapped; dirty connector; power below the threshold.
- Where to study it: [26.7](../lezioni/L26_interfacce.md#l26_7), [10.4](../lezioni/L10_fibra_e_moduli.md#l10_4)

**29. The IP phone or the AP does not turn on**

- First check: Look at the port's PoE and at the switch's power budget.
- Command: `show power inline`
- Possible causes: switch power budget used up; port with `power inline never`; device class higher than the port allows.
- Where to study it: [29.5](../lezioni/L29_bordo_rete.md#l29_5)

**30. A device does not appear in the MAC address table**

- First check: If the switch does not see its MAC address, the problem is lower down: cable, port, network card.
- Command: `show mac address-table`
- Possible causes: port down; cable; device turned off; MAC address on the wrong port; silent device: the entry expires after a few minutes.
- Where to study it: [65.4](../lezioni/L65_troubleshooting.md#l65_4), [12.7](../lezioni/L12_switch.md#l12_7)

<a id="e_vlan"></a>

## VLANs, trunks, Spanning Tree, EtherChannel

**31. The PC is connected and the port is up, but the PC cannot talk to anyone**

- First check: Check which VLAN the port is in, and that the VLAN exists.
- Command: `show vlan brief`
- Possible causes: port in the wrong VLAN; VLAN deleted (the port stays assigned to it and stops working); VLAN never created on this switch.
- Where to study it: [27.6](../lezioni/L27_vlan.md#l27_6), [52.4](../lezioni/L52_client_non_connessi.md#l52_4), [65.7](../lezioni/L65_troubleshooting.md#l65_7)

**32. The trunk is up, but one VLAN does not get through**

- First check: Read the lists of allowed and active VLANs on the trunk, on both sides.
- Command: `show interfaces trunk`
- Possible causes: VLAN removed from the list; `allowed vlan` typed **without** `add`, which replaced the list; VLAN not created on one of the two switches.
- Where to study it: [28.5](../lezioni/L28_trunk.md#l28_5), [36.7](../lezioni/L36_inter_vlan.md#l36_7)

**33. After you “added” a VLAN to the trunk, all the others stopped**

- First check: Reread the `switchport trunk allowed vlan` line.
- Command: `show interfaces trunk`
- Possible causes: `switchport trunk allowed vlan 50` instead of `switchport trunk allowed vlan add 50`.
- Where to study it: [28.5](../lezioni/L28_trunk.md#l28_5)

**34. The message `%CDP-4-NATIVE_VLAN_MISMATCH`**

- First check: Compare the native VLAN on the two sides of the trunk.
- Command: `show interfaces trunk`
- Possible causes: different native VLANs at the two ends.
- Where to study it: [28.4](../lezioni/L28_trunk.md#l28_4), [46.2](../lezioni/L46_syslog_ntp.md#l46_2)

**35. The link between two switches stays in access mode instead of becoming a trunk**

- First check: Look at the administrative mode and the operational mode, on both sides.
- Command: `show interfaces gigabitEthernet 0/1 switchport`
- Possible causes: both sides `dynamic auto`: neither one asks for a trunk; one side `trunk` with `nonegotiate` and the other `dynamic auto`; one side set to `access`.
- Where to study it: [28.6](../lezioni/L28_trunk.md#l28_6)

**36. The phone works but the PC connected behind it does not (or the other way around)**

- First check: Check the port's data VLAN and voice VLAN, and that the voice VLAN is carried on the trunks.
- Command: `show interfaces fastEthernet 0/1 switchport`
- Possible causes: if the PC does not work, data VLAN wrong on the port or missing from the trunk; if the phone does not work, missing `switchport voice vlan`, voice VLAN missing from the trunk, or CDP or LLDP turned off, so the phone does not discover the voice VLAN.
- Where to study it: [29.4](../lezioni/L29_bordo_rete.md#l29_4), [33.6](../lezioni/L33_cdp_lldp.md#l33_6)

**37. The traffic of one VLAN takes a long way around, or goes through a weak switch**

- First check: Check which switch is the root for **that** VLAN.
- Command: `show spanning-tree vlan 10`
- Possible causes: root elected by MAC address, with the default priorities; `root primary` entered only for some VLANs; different cost tables on the switches, short on one and long on another (`show spanning-tree summary`).
- Where to study it: [30.4](../lezioni/L30_stp.md#l30_4), [30.5](../lezioni/L30_stp.md#l30_5), [31.4](../lezioni/L31_rapid_pvst.md#l31_4)

**38. The network slows down until it stops, and all the lights blink together**

- First check: Look for a loop: a new cable between two wall jacks, a switch brought from home. If you find it, unplug that cable.
- Command: `show spanning-tree vlan 10`
- Possible causes: Layer 2 loop without effective STP; access port without BPDU guard.
- Where to study it: [30.2](../lezioni/L30_stp.md#l30_2), [31.6](../lezioni/L31_rapid_pvst.md#l31_6)

**39. The message `%SW_MATM-4-MACFLAP_NOTIF`**

- First check: The same MAC address appears on two ports: see which ones they are, and look for a loop between them.
- Command: `show spanning-tree vlan 10`
- Possible causes: Layer 2 loop; two links that were meant to be an EtherChannel but are not; a Wi-Fi client that moves from one AP to another.
- Where to study it: [30.2](../lezioni/L30_stp.md#l30_2), [32.2](../lezioni/L32_etherchannel.md#l32_2)

**40. A port is blocked with `*ROOT_Inc` or `*LOOP_Inc`**

- First check: A protection has seen something suspicious: read the log.
- Command: `show spanning-tree inconsistentports`
- Possible causes: root guard: a switch on the other side is advertising a better priority; loop guard: the BPDUs have disappeared.
- Where to study it: [31.7](../lezioni/L31_rapid_pvst.md#l31_7)

**41. The EtherChannel does not form: ports marked `(I)` or `(s)`**

- First check: Compare the mode and the settings of the ports on both sides.
- Command: `show etherchannel summary`
- Possible causes: `on` on one side and LACP on the other; `passive` on both sides; ports with different speed, duplex, or VLANs.
- Where to study it: [32.5](../lezioni/L32_etherchannel.md#l32_5), [32.8](../lezioni/L32_etherchannel.md#l32_8)

**42. The CDP or LLDP neighbors do not appear**

- First check: Check that the protocol is enabled on both sides.
- Command: `show cdp neighbors`
- Possible causes: `no cdp run` or `no cdp enable`; LLDP turned off (on many Cisco devices it is off by default).
- Where to study it: [33.4](../lezioni/L33_cdp_lldp.md#l33_4), [33.6](../lezioni/L33_cdp_lldp.md#l33_6)

<a id="e_l2sic"></a>

## Layer 2 security

**43. The port shuts down as soon as you connect a second device**

- First check: Read the port security status of the port.
- Command: `show port-security interface GigabitEthernet1/0/7`
- Possible causes: `maximum 1` and violation mode `shutdown`; sticky MAC addresses learned from another device.
- Where to study it: [57.3](../lezioni/L57_port_security.md#l57_3), [57.5](../lezioni/L57_port_security.md#l57_5)

**44. You configured port security, but it does nothing**

- First check: Check that the line `switchport port-security` is there on its own.
- Command: `show port-security interface GigabitEthernet1/0/7`
- Possible causes: the command that turns it on is missing.
- Where to study it: [57.3](../lezioni/L57_port_security.md#l57_3)

**45. After you turn on DHCP snooping, nobody gets an address**

- First check: Check the trusted port toward the server, and option 82.
- Command: `show ip dhcp snooping`
- Possible causes: port toward the server or the router not set to `trust`; option 82 added by the switch and rejected by the server.
- Where to study it: [58.3](../lezioni/L58_snooping_dai.md#l58_3), [58.5](../lezioni/L58_snooping_dai.md#l58_5)

**46. Snooping is “enabled” but blocks nothing**

- First check: Look at the list of VLANs being checked.
- Command: `show ip dhcp snooping`
- Possible causes: missing `ip dhcp snooping vlan …` (the VLAN list is empty or does not include the right one); the intruder's port configured as `trust`. If instead the status is not “enabled”, the global command `ip dhcp snooping`, which turns the feature on, is missing.
- Where to study it: [58.3](../lezioni/L58_snooping_dai.md#l58_3)

**47. After you turn on DAI, the PCs stop communicating**

- First check: Check the snooping binding table and the devices with a static address.
- Command: `show ip arp inspection statistics vlan 10`
- Possible causes: DAI turned on before the PCs had an entry in the table; static addresses with no `arp access-list`; untrusted trunk.
- Where to study it: [58.6](../lezioni/L58_snooping_dai.md#l58_6)

<a id="e_ip"></a>

## Addresses and routing

**48. IOS rejects the interface address**

- First check: Read the message: network address, broadcast address, or overlap.
- Command: `show ip interface brief`
- Possible causes: network or broadcast address; same network as another interface (`overlaps with`).
- Where to study it: [35.3](../lezioni/L35_primo_router.md#l35_3), [36.3](../lezioni/L36_inter_vlan.md#l36_3)

**49. The router interface is `administratively down`**

- First check: Router interfaces are shut down by default.
- Command: `show ip interface brief`
- Possible causes: missing `no shutdown`; configuration restored from another router, which does not contain `no shutdown`.
- Where to study it: [35.3](../lezioni/L35_primo_router.md#l35_3), [48.2](../lezioni/L48_configurazioni_software.md#l48_2)

**50. The subinterface does not accept the address**

- First check: Enter the VLAN first, then the address.
- Command: `show running-config interface GigabitEthernet0/0/1`
- Possible causes: `ip address` before `encapsulation dot1Q`.
- Where to study it: [36.3](../lezioni/L36_inter_vlan.md#l36_3)

**51. Nothing gets through between two VLANs, but inside each VLAN everything works**

- First check: Check the router or the L3 switch: gateways, subinterfaces, trunk.
- Command: `show ip interface brief`
- Possible causes: subinterface with the wrong VLAN; trunk to the router without that VLAN; L3 switch without `ip routing`.
- Where to study it: [36.4](../lezioni/L36_inter_vlan.md#l36_4), [36.5](../lezioni/L36_inter_vlan.md#l36_5), [36.7](../lezioni/L36_inter_vlan.md#l36_7)

**52. The VLAN interface (SVI) stays down**

- First check: Check that the VLAN exists and that at least one active port carries it.
- Command: `show ip interface brief`, then `show vlan brief`
- Possible causes: VLAN not created; no active port, access or trunk, that carries that VLAN; missing `no shutdown` on the SVI.
- Where to study it: [25.5](../lezioni/L25_configurazione_base_ssh.md#l25_5), [36.5](../lezioni/L36_inter_vlan.md#l36_5)

**53. Ping works from the router, but not from the PCs**

- First check: Test from the router, **using a LAN address as the source**: this checks the return path too.
- Command: `ping 192.168.10.130 source 192.168.10.189`
- Possible causes: missing return route on another router.
- Where to study it: [37.4](../lezioni/L37_statiche_ipv4.md#l37_4), [38.6](../lezioni/L38_statiche_ipv6.md#l38_6), [65.5](../lezioni/L65_troubleshooting.md#l65_5)

**54. `% Network not in table` for an address that you can actually reach**

- First check: This is normal: only the default route covers the address.
- Command: `show ip route`
- Possible causes: no fault: there is no specific entry, so the router uses the default route.
- Where to study it: [34.8](../lezioni/L34_router_decide.md#l34_8)

**55. The static route is in the configuration but not in the routing table**

- First check: Check that the next hop is reachable and that the interface is up.
- Command: `show ip route static`
- Possible causes: next hop mistyped; exit interface down; another source with a lower administrative distance for the same network.
- Where to study it: [37.6](../lezioni/L37_statiche_ipv4.md#l37_6), [38.6](../lezioni/L38_statiche_ipv6.md#l38_6)

**56. An IPv6 static route is rejected**

- First check: With a link-local next hop, you also need the exit interface.
- Command: `show ipv6 route static`
- Possible causes: link-local next hop without an interface; your own link-local address instead of the neighbor's.
- Where to study it: [38.4](../lezioni/L38_statiche_ipv6.md#l38_4), [38.6](../lezioni/L38_statiche_ipv6.md#l38_6)

**57. The backup route takes the place of the main one even when everything is working**

- First check: Compare the administrative distances.
- Command: `show ip route`
- Possible causes: floating static route with a lower distance than the routing protocol's.
- The opposite case, a backup that does **not** take over when the cable breaks: the main route stays in the table because its next hop resolves through the default route. Write the main route with both interface and next hop ([37.6](../lezioni/L37_statiche_ipv4.md#l37_6)).
- Where to study it: [37.7](../lezioni/L37_statiche_ipv4.md#l37_7), [34.5](../lezioni/L34_router_decide.md#l34_5)

**58. The router sends an ARP request for every Internet address**

- First check: Look at how the default route is written.
- Command: `show ip arp`
- Possible causes: default route that gives only the Ethernet interface, with no next hop.
- Where to study it: [37.6](../lezioni/L37_statiche_ipv4.md#l37_6)

**59. An ARP entry stays `Incomplete`**

- First check: The neighbor is not answering ARP: check that it exists and is on the same network.
- Command: `show ip arp`
- Possible causes: neighbor turned off; wrong address; different VLAN.
- Where to study it: [65.4](../lezioni/L65_troubleshooting.md#l65_4), [37.8](../lezioni/L37_statiche_ipv4.md#l37_8)

<a id="e_ospf"></a>

## OSPF and the redundant gateway

**60. OSPF finds no neighbors**

- First check: Compare the two sides: area, network and mask, timers, passive interfaces.
- Command: `show ip ospf interface GigabitEthernet0/0/2`
- Possible causes: different area; different subnet or mask; different hello and dead timers; passive interface; an ACL that blocks OSPF.
- Where to study it: [40.6](../lezioni/L40_ospf_reti.md#l40_6), [65.8](../lezioni/L65_troubleshooting.md#l65_8)

**61. A message that begins with `%OSPF-4-DUP_RTRID`**

- First check: Two routers have the same router ID.
- Command: `show ip protocols`
- Possible causes: router ID copied from another router.
- Where to study it: [40.6](../lezioni/L40_ospf_reti.md#l40_6)

**62. Neighbors stuck in `EXSTART` or `EXCHANGE`**

- First check: Compare the MTU of the two interfaces.
- Command: `show ip ospf neighbor`
- Possible causes: different MTU on the two sides.
- Where to study it: [40.6](../lezioni/L40_ospf_reti.md#l40_6), [41.7](../lezioni/L41_ospfv3.md#l41_7)

**63. `2WAY/DROTHER` neighbors on a LAN**

- First check: This is normal between two routers that are neither DR nor BDR.
- Command: `show ip ospf neighbor`
- Possible causes: no fault, if there is a DR on the segment; if there is no DR, priority 0 on all the routers.
- Where to study it: [40.5](../lezioni/L40_ospf_reti.md#l40_5)

**64. The path chosen by OSPF is not the one you expected**

- First check: Check the costs and the reference bandwidth on **all** the routers.
- Command: `show ip ospf interface brief`
- Possible causes: different `auto-cost reference-bandwidth` values on the routers; cost entered by hand.
- Where to study it: [39.5](../lezioni/L39_ospf.md#l39_5)

**65. Everything works, but slowly: the traffic is using the backup line**

- First check: Find out why the main path is missing: OSPF neighbors and ACLs.
- Command: `show ip ospf neighbor`
- Possible causes: an ACL that does not permit OSPF: the backup works so well that it hides the fault.
- Where to study it: [65.8](../lezioni/L65_troubleshooting.md#l65_8)

**66. OSPFv3 does not start: `NORTRID` message**

- First check: The router has no ID.
- Command: `show running-config`
- Possible causes: router with no IPv4 address and no `router-id`.
- Where to study it: [41.7](../lezioni/L41_ospfv3.md#l41_7)

**67. An advertised network is missing from the other OSPF routers**

- First check: Check OSPF on the LAN of the router that **has** the network.
- Command: `show ip ospf interface brief`
- Possible causes: OSPF not active on that interface; static route with a lower AD for the same prefix.
- Where to study it: [41.7](../lezioni/L41_ospfv3.md#l41_7), [39.7](../lezioni/L39_ospf.md#l39_7)

**68. Two HSRP routers are both `Active`**

- First check: They cannot hear each other: compare the group, the version, and the link.
- Command: `show standby brief`
- Possible causes: different group number or version; VLAN or trunk broken between the two.
- Where to study it: [42.4](../lezioni/L42_hsrp_vrrp.md#l42_4)

**69. After a failure, the gateway does not go back to the main router**

- First check: Check preempt.
- Command: `show standby brief`
- Possible causes: missing `standby 10 preempt` (in HSRP it is off by default).
- Where to study it: [42.4](../lezioni/L42_hsrp_vrrp.md#l42_4), [42.6](../lezioni/L42_hsrp_vrrp.md#l42_6)

<a id="e_servizi"></a>

## DHCP, DNS, NAT, and ACLs

**70. DHCP hands out addresses already used by devices with static addresses**

- First check: Check the exclusions.
- Command: `show ip dhcp conflict`
- Possible causes: pool created before the exclusions; exclusions forgotten.
- Where to study it: [43.5](../lezioni/L43_dhcpv4.md#l43_5)

**71. Clients on a network far from the server do not get addresses**

- First check: Check the relay on the gateway interface of **that** network.
- Command: `show ip interface GigabitEthernet0/0/1.10 | include Helper`
- Possible causes: missing `ip helper-address`; missing route from the router to the server, or missing return route from the server to the clients' network; no pool on the server for the remote network.
- Where to study it: [43.7](../lezioni/L43_dhcpv4.md#l43_7)

**72. Clients get an address, but their gateway disappears when a router fails**

- First check: Look at the `default-router` of the pool.
- Command: `show running-config`
- Possible causes: the router's real address instead of the HSRP VIP.
- Where to study it: [43.5](../lezioni/L43_dhcpv4.md#l43_5)

**73. Just one internal network cannot reach the Internet**

- First check: Check the NAT `inside` interfaces.
- Command: `show ip nat statistics`
- Possible causes: missing `ip nat inside` on that interface; network not selected by the NAT ACL.
- Where to study it: [45.8](../lezioni/L45_nat.md#l45_8)

**74. Nobody can reach the Internet**

- First check: Look at the default route and at whether the router itself can reach the Internet, then at inside and outside and the translation table.
- Command: `show ip route`, then `show ip nat statistics`
- Possible causes: line down or default route missing; `inside` and `outside` swapped or missing; NAT ACL that does not select the internal networks.
- Where to study it: [45.8](../lezioni/L45_nat.md#l45_8)

**75. Only one device at a time can reach the Internet**

- First check: Look for `overload` in the rule: without it, each device takes up a whole public address.
- Command: `show running-config | include ip nat`
- Possible causes: missing `overload`: the first device takes the only address and the others wait. With a pool of addresses, the same thing happens when the pool is exhausted.
- Where to study it: [45.8](../lezioni/L45_nat.md#l45_8)

**76. An ACL blocks someone it should not, or lets everything through**

- First check: Read the entries **in order**, and the counters.
- Command: `show access-lists`
- Possible causes: more general entry before the specific one; implicit `deny` at the end; wildcard written as a mask; source port in place of the destination port.
- Where to study it: [55.2](../lezioni/L55_acl_standard.md#l55_2), [55.3](../lezioni/L55_acl_standard.md#l55_3), [56.2](../lezioni/L56_acl_estese.md#l56_2), [56.3](../lezioni/L56_acl_estese.md#l56_3)

**77. The ACL is written correctly but does nothing**

- First check: Check where it is applied and in which direction.
- Command: `show ip interface`
- Possible causes: ACL not applied; wrong direction; wrong interface.
- Where to study it: [55.5](../lezioni/L55_acl_standard.md#l55_5), [56.5](../lezioni/L56_acl_estese.md#l56_5)

<a id="e_gestione"></a>

## Access, logs, time, backups

**78. `% Invalid input detected at '^' marker.`**

- First check: Check the mode (the prompt) and the spelling.
- Command: `?`
- Possible causes: command entered in the wrong mode; misspelled word.
- Where to study it: [24.4](../lezioni/L24_ios.md#l24_4), [24.5](../lezioni/L24_ios.md#l24_5)

**79. The console shows strange characters, or nothing**

- First check: Check the settings of the terminal program: 9600 8N1, no flow control.
- Command: none: you fix it in the terminal program
- Possible causes: wrong speed; wrong COM port; cable plugged into the network port instead of CONSOLE; missing driver for the USB adapter.
- Where to study it: [24.3](../lezioni/L24_ios.md#l24_3)

**80. A mistyped word freezes the console for several seconds (`Translating…`)**

- First check: IOS is looking for a computer with that name.
- Command: `show running-config`
- Possible causes: missing `no ip domain-lookup`.
- Where to study it: [24.5](../lezioni/L24_ios.md#l24_5)

**81. You cannot log in over SSH**

- First check: Make sure that the device replies to ping, then check keys, version, vty lines, and user.
- Command: `ping` from the PC; then, from the console, `show ip ssh`
- Possible causes: missing domain name and RSA keys, or key too short (less than 768 bits; on recent versions of IOS XE, from 17.10 or 17.11, less than 2048); vty lines without `login local` or without `transport input ssh`; `access-class` ACL that does not permit your PC; switch with the SVI shut down or, if you are coming from another network, without `ip default-gateway`.
- Where to study it: [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6), [55.8](../lezioni/L55_acl_standard.md#l55_8)

**82. After `aaa new-model`, nobody can log in when the server is down**

- First check: Log in from the console with the local user and read the authentication method list.
- Command: `show running-config | section aaa`
- Possible causes: missing `local` fallback in the list; console tied to the server.
- Where to study it: [54.6](../lezioni/L54_aaa.md#l54_6), [54.7](../lezioni/L54_aaa.md#l54_7)

**83. You unplugged a cable as a test, and no message appears in your SSH session**

- First check: Logs go to the console, not to your session.
- Command: `terminal monitor`
- Possible causes: missing `terminal monitor`.
- Where to study it: [46.4](../lezioni/L46_syslog_ntp.md#l46_4)

**84. The logs do not reach the syslog server**

- First check: Check the server, the level, and the source interface.
- Command: `show logging`
- Possible causes: `logging trap` level number too low; server unreachable or filtered.
- Where to study it: [46.3](../lezioni/L46_syslog_ntp.md#l46_3), [46.4](../lezioni/L46_syslog_ntp.md#l46_4)

**85. The time in the logs is wrong, or has an asterisk in front of it**

- First check: Check the clock and the NTP synchronization.
- Command: `show ntp status`
- Possible causes: NTP not synchronized; time zone or daylight saving time not set.
- Where to study it: [46.5](../lezioni/L46_syslog_ntp.md#l46_5), [46.6](../lezioni/L46_syslog_ntp.md#l46_6)

**86. After you restore the backup, all the interfaces are shut down**

- First check: IOS does not write `no shutdown` in the saved configuration.
- Command: `show ip interface brief`
- Possible causes: configuration copied to a new router, whose interfaces are shut down by default.
- Where to study it: [48.2](../lezioni/L48_configurazioni_software.md#l48_2)

**87. SNMP does not answer**

- First check: Check that the server can reach the device, then the version, the community or user, and the ACL that limits who can query it.
- Command: `show running-config | include snmp-server`; for SNMPv3, `show snmp user`
- Possible causes: wrong community; community ACL that does not permit the server; in SNMPv3, different user, keys, or security level; UDP 161 blocked.
- Where to study it: [47.5](../lezioni/L47_snmp.md#l47_5), [47.6](../lezioni/L47_snmp.md#l47_6)

<a id="e_oltre"></a>

## VPNs, tunnels, and topics beyond the exam

**88. The IPsec tunnel does not come up**

- First check: Check the two phases, and the IKE and ESP traffic along the path.
- Command: `show crypto ikev2 sa`
- Possible causes: keys or proposals that do not match on the two sides; UDP 500 and 4500 or ESP blocked; wrong peer address.
- Where to study it: [59.5](../lezioni/L59_vpn_ipsec.md#l59_5), [59.6](../lezioni/L59_vpn_ipsec.md#l59_6)

**89. The tunnel comes up and then goes down with `%TUN-5-RECURDOWN`**

- First check: The router is learning the tunnel destination **through the tunnel itself**.
- Command: `show ip route`
- Possible causes: recursive routing: a route advertised inside the tunnel covers the destination address.
- Where to study it: [66.7](../lezioni/L66_progetto_finale.md#l66_7)

**90. The BGP neighbor stays in the `Active` state**

- First check: The router is knocking and nobody opens the door: check the address, the AS, and reachability.
- Command: `show ip bgp summary`
- Possible causes: wrong neighbor address; wrong remote AS; TCP 179 blocked; neighbor not configured on the other side.
- Where to study it: [70.3](../lezioni/L70_bgp.md#l70_3)

**91. BGP does not advertise your prefix**

- First check: `network` needs the same network, with the same mask, in the routing table.
- Command: `show ip bgp`
- Possible causes: only the subnets are in the table: the exact route is missing (for example, one to `Null0`).
- Where to study it: [70.6](../lezioni/L70_bgp.md#l70_6)

**92. QoS does nothing**

- First check: Check where the queue builds up and whether the markings arrive.
- Command: `show policy-map interface GigabitEthernet0/0/0 output`
- Possible causes: queues on a fast port in front of a slow line, without `shape`; `mls qos` turned on and untrusted ports that reset the markings to zero.
- Where to study it: [71.5](../lezioni/L71_qos.md#l71_5), [71.7](../lezioni/L71_qos.md#l71_7)

**93. The Ansible playbook fails with `UNREACHABLE` or `FAILED`**

- First check: Read the message from the run you have already done: is it the connection or a command? Do not run the playbook again blindly: it can change the devices.
- Command: `ansible-playbook -i inventory.yml playbook.yml --syntax-check`, then with `--check`
- Possible causes: host unreachable or wrong credentials; configuration command inside `ios_command`; YAML syntax error.
- Where to study it: [62.4](../lezioni/L62_ansible.md#l62_4), [62.7](../lezioni/L62_ansible.md#l62_7), [62.9](../lezioni/L62_ansible.md#l62_9)

**94. An API answers `401` or `403`**

- First check: The problem is identity, not the network.
- Command: `curl -i` with the `Authorization` header ([74.2](../lezioni/L74_python_api.md#l74_2)); do not paste the token into chats or tickets
- Possible causes: missing or expired token (401); user without permission (403).
- Where to study it: [74.3](../lezioni/L74_python_api.md#l74_3), [74.4](../lezioni/L74_python_api.md#l74_4)

---

[← Appendix D · The CCNA v2.0 exam objectives](D_obiettivi.md) · [Contents](../README.md#contents) · [Appendix F · Integrated labs →](F_laboratori_integrati.md)
