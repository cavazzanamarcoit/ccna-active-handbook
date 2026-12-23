# CCNA Active Handbook

**Accademia Attiva** · version 0.9.1 in English · December 2026

A free book that takes you from zero to the **CCNA 200-301 v2.0** exam. You follow the network of Rossi's Garage as it grows: from three computers and a box from the provider to several sites, Wi-Fi, security, and automation.

You learn by doing: every lesson asks questions before it explains, gives you examples to complete, and ends with a quiz with explained solutions.

*In italiano: questa è l'edizione inglese del [Manuale CCNA attivo](https://github.com/cavazzanamarcoit/manuale-ccna-attivo).*

## What is inside

- 76 lessons and 6 appendices, with a glossary, reference tables, commands, exam objectives, and a troubleshooting guide
- 190 figures
- questions, exercises, and a quiz with solutions in every lesson
- 8 integrated labs

## How to read it

| Format | When to use it |
| --- | --- |
| **PDF** | computer, tablet, and printing |
| **EPUB** | phone and e-reader |
| **Markdown** | reading here in the browser |

You can download the PDF and the EPUB from [Releases](https://github.com/cavazzanamarcoit/ccna-active-handbook/releases). To start reading right away, open [Lesson 1](lezioni/L01_come_usare_il_libro.md). File and folder names are in Italian, the same as in the Italian edition; the text is all in English.

## Where it stands

This is version **0.9.1**: the text is complete, and we are looking for readers to put it to the test.

- **Artificial intelligence.** The text, figures, and questions were prepared, checked, and translated with the help of AI, comparing them with 600 recorded sources. No human expert has yet reviewed them in full.
- **Labs.** They have not been run on real devices or in Packet Tracer: configurations and results were simulated with programs or checked against the documentation. If your output is different, trust what you see.
- **Exam.** Before you book, always check the current exam topics on Cisco's website.

Found a mistake? [Here is how to report it](CONTRIBUTING.md): it is the most useful help you can give.

## Contents

### Part 0 · Before you begin

- [Lesson 1 · How to use this book (and how learning really works)](lezioni/L01_come_usare_il_libro.md)
- [Lesson 2 · Your lab](lezioni/L02_il_tuo_laboratorio.md)

### Part I · The language of machines

- [Lesson 3 · What a network is](lezioni/L03_che_cos_e_una_rete.md)
- [Lesson 4 · Bits, bytes, and binary numbers](lezioni/L04_bit_byte_binario.md)
- [Lesson 5 · Hexadecimal](lezioni/L05_esadecimale.md)
- [Lesson 6 · Speed and units](lezioni/L06_velocita_e_misure.md)

### Part II · How messages travel

- [Lesson 7 · Shared rules: protocols and layers](lezioni/L07_protocolli_e_livelli.md)
- [Lesson 8 · Devices and topologies](lezioni/L08_dispositivi_e_topologie.md)
- [Lesson 9 · Copper: signals, cables, and connectors](lezioni/L09_rame.md)
- [Lesson 10 · Fiber and transceivers](lezioni/L10_fibra_e_moduli.md)
- [Lesson 11 · Ethernet: the frame and the MAC address](lezioni/L11_ethernet_frame_mac.md)
- [Lesson 12 · How a switch learns and forwards](lezioni/L12_switch.md)

### Part III · Addresses and destinations

- [Lesson 13 · IPv4: address, mask, and gateway](lezioni/L13_ipv4.md)
- [Lesson 14 · Public, private, and special addresses](lezioni/L14_indirizzi_speciali.md)
- [Lesson 15 · Subnetting 1: finding the network, broadcast, and hosts](lezioni/L15_subnetting_1.md)
- [Lesson 16 · Subnetting 2: dividing a network](lezioni/L16_subnetting_2.md)
- [Lesson 17 · Subnetting 3: VLSM and the addressing plan](lezioni/L17_subnetting_3.md)
- [Lesson 18 · IPv6: why it exists and how to write it](lezioni/L18_ipv6.md)
- [Lesson 19 · IPv6: prefixes and address assignment](lezioni/L19_ipv6_prefissi.md)
- [Lesson 20 · ARP: from IP to MAC](lezioni/L20_arp.md)
- [Lesson 21 · ICMP, ping, traceroute, and Neighbor Discovery](lezioni/L21_icmp_ping_traceroute.md)
- [Lesson 22 · TCP and UDP](lezioni/L22_tcp_udp.md)
- [Lesson 23 · The client: configuring and checking](lezioni/L23_client.md)

### Part IV · Hands on the devices

- [Lesson 24 · First meeting with Cisco IOS](lezioni/L24_ios.md)
- [Lesson 25 · Basic configuration and SSH access](lezioni/L25_configurazione_base_ssh.md)
- [Lesson 26 · Interfaces: status, speed, duplex, and errors](lezioni/L26_interfacce.md)
- [Lesson 27 · VLANs and access ports](lezioni/L27_vlan.md)
- [Lesson 28 · 802.1Q trunks](lezioni/L28_trunk.md)
- [Lesson 29 · Connecting the network edge](lezioni/L29_bordo_rete.md)
- [Lesson 30 · Why we need STP and the root bridge](lezioni/L30_stp.md)
- [Lesson 31 · Rapid PVST+ in practice](lezioni/L31_rapid_pvst.md)
- [Lesson 32 · EtherChannel and LACP](lezioni/L32_etherchannel.md)
- [Lesson 33 · CDP and LLDP](lezioni/L33_cdp_lldp.md)

### Part V · Finding the way

- [Lesson 34 · How a router decides](lezioni/L34_router_decide.md)
- [Lesson 35 · First router and Layer 3 links](lezioni/L35_primo_router.md)
- [Lesson 36 · Inter-VLAN routing](lezioni/L36_inter_vlan.md)
- [Lesson 37 · IPv4 static routes](lezioni/L37_statiche_ipv4.md)
- [Lesson 38 · IPv6 static routes](lezioni/L38_statiche_ipv6.md)
- [Lesson 39 · OSPF: how routers talk to each other](lezioni/L39_ospf.md)
- [Lesson 40 · OSPFv2: point-to-point and broadcast](lezioni/L40_ospf_reti.md)
- [Lesson 41 · OSPFv3 for IPv6](lezioni/L41_ospfv3.md)
- [Lesson 42 · HSRP and VRRP](lezioni/L42_hsrp_vrrp.md)

### Part VI · Services that make everything work

- [Lesson 43 · DHCPv4](lezioni/L43_dhcpv4.md)
- [Lesson 44 · DNS](lezioni/L44_dns.md)
- [Lesson 45 · NAT and PAT](lezioni/L45_nat.md)
- [Lesson 46 · Syslog and clocks](lezioni/L46_syslog_ntp.md)
- [Lesson 47 · SNMP](lezioni/L47_snmp.md)
- [Lesson 48 · Managing configurations and software](lezioni/L48_configurazioni_software.md)

### Part VII · Without wires

- [Lesson 49 · Radio waves and Wi-Fi](lezioni/L49_wifi_radio.md)
- [Lesson 50 · Wireless architectures](lezioni/L50_architetture_wireless.md)
- [Lesson 51 · Wi-Fi security](lezioni/L51_sicurezza_wifi.md)
- [Lesson 52 · Clients that won't connect](lezioni/L52_client_non_connessi.md)

### Part VIII · Defending the network

- [Lesson 53 · Thinking about security](lezioni/L53_sicurezza_concetti.md)
- [Lesson 54 · AAA with TACACS+ and RADIUS](lezioni/L54_aaa.md)
- [Lesson 55 · Standard ACLs](lezioni/L55_acl_standard.md)
- [Lesson 56 · Extended ACLs](lezioni/L56_acl_estese.md)
- [Lesson 57 · Port security and storm control](lezioni/L57_port_security.md)
- [Lesson 58 · DHCP snooping, DAI, and RA guard](lezioni/L58_snooping_dai.md)
- [Lesson 59 · VPNs and IPsec](lezioni/L59_vpn_ipsec.md)

### Part IX · The modern network

- [Lesson 60 · Hypervisors, VMs, and containers](lezioni/L60_virtualizzazione.md)
- [Lesson 61 · Ways of managing a network](lezioni/L61_gestione_rete.md)
- [Lesson 62 · Structured data and Ansible](lezioni/L62_ansible.md)
- [Lesson 63 · Asking AI for help](lezioni/L63_prompt_ai.md)
- [Lesson 64 · Agentic AI and network assistants](lezioni/L64_ai_agentica.md)

### Part X · Putting it all together

- [Lesson 65 · Troubleshooting method and packet captures](lezioni/L65_troubleshooting.md)
- [Lesson 66 · Final project: the third site](lezioni/L66_progetto_finale.md)
- [Lesson 67 · Documentation and the life of a network](lezioni/L67_documentazione.md)
- [Lesson 68 · Getting ready for the exam](lezioni/L68_verso_esame.md)

### Part XI · Beyond the exam

- [Lesson 69 · Multi-area OSPF](lezioni/L69_ospf_multiarea.md)
- [Lesson 70 · BGP: talking to the Internet](lezioni/L70_bgp.md)
- [Lesson 71 · QoS: setting priorities](lezioni/L71_qos.md)
- [Lesson 72 · SD-WAN and modern sites](lezioni/L72_sdwan.md)
- [Lesson 73 · Security beyond ACLs](lezioni/L73_sicurezza_avanzata.md)
- [Lesson 74 · Automation with Python and APIs](lezioni/L74_python_api.md)
- [Lesson 75 · Observing the network](lezioni/L75_osservare.md)
- [Lesson 76 · The job](lezioni/L76_mestiere.md)

### Appendices

- [Appendix A · Glossary](appendici/A_glossario.md)
- [Appendix B · Reference tables](appendici/B_tavole.md)
- [Appendix C · IOS commands by task](appendici/C_comandi.md)
- [Appendix D · The CCNA v2.0 exam objectives](appendici/D_obiettivi.md)
- [Appendix E · From symptom to cause](appendici/E_sintomi.md)
- [Appendix F · Integrated labs](appendici/F_laboratori_integrati.md)

## License

© 2026 Accademia Attiva. The text and figures are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en): you may share and adapt them if you give credit, for noncommercial purposes and under the same license. The full text is in [LICENSE](LICENSE).

Suggested citation: *CCNA Active Handbook*, Accademia Attiva, version 0.9.1, 2026, CC BY-NC-SA 4.0.

## Trademarks

This is an independent work: it is not endorsed or sponsored by Cisco. Cisco, CCNA, IOS, Catalyst, and Packet Tracer are trademarks of their respective owners. Rossi's Garage, the people, the other companies, and their networks are fictional.
