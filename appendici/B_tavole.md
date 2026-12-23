<a id="b"></a>

# Appendix B · Reference tables

Here, in one place, are the numbers you need all the time: for working out addresses, for recognizing a service from its port, for choosing between two routes. Use them to **check** a calculation, not to skip it: every table points to the lesson that explains where the numbers come from (for example, **15.3** is Lesson 15, section 3). Every value that can be calculated has been recalculated with a program and compared with the tables in the lessons.

**The tables:** [Powers of two and binary place values](#b_1) · [Masks and prefixes from /8 to /32](#b_2) · [Dividing a /24](#b_3) · [Hexadecimal](#b_4) · [Ports and protocols](#b_5) · [Administrative distances](#b_6) · [OSPF and STP costs](#b_7) · [Syslog levels](#b_8) · [Special IPv4 addresses](#b_9) · [Special IPv6 addresses](#b_10) · [ICMP messages and useful numbers](#b_11) · [Cables, fiber, and modules](#b_12) · [Wi-Fi: bands, channels, signal](#b_13) · [PoE](#b_14) · [DSCP](#b_15)

<a id="b_1"></a>

## Powers of two and binary place values

With *n* bits you can write 2ⁿ combinations, from 0 to 2ⁿ − 1. The place values of an octet are the powers from 2⁷ to 2⁰. Explained in [4.5](../lezioni/L04_bit_byte_binario.md#l04_5), [4.7](../lezioni/L04_bit_byte_binario.md#l04_7); tables [T-L04-02](../lezioni/L04_bit_byte_binario.md#t-l04-02) and [T-L04-03](../lezioni/L04_bit_byte_binario.md#t-l04-03).

| n | 2ⁿ | possible values with n bits |
| --- | --- | --- |
| 0 | 1 | from 0 to 0 |
| 1 | 2 | from 0 to 1 |
| 2 | 4 | from 0 to 3 |
| 3 | 8 | from 0 to 7 |
| 4 | 16 | from 0 to 15 |
| 5 | 32 | from 0 to 31 |
| 6 | 64 | from 0 to 63 |
| 7 | 128 | from 0 to 127 |
| 8 | 256 | from 0 to 255 |
| 9 | 512 | from 0 to 511 |
| 10 | 1,024 | from 0 to 1,023 |
| 11 | 2,048 | from 0 to 2,047 |
| 12 | 4,096 | from 0 to 4,095 |
| 13 | 8,192 | from 0 to 8,191 |
| 14 | 16,384 | from 0 to 16,383 |
| 15 | 32,768 | from 0 to 32,767 |
| 16 | 65,536 | from 0 to 65,535 |
| 24 | 16,777,216 | from 0 to 16,777,215 |
| 32 | 4,294,967,296 | from 0 to 4,294,967,295 |

**The place values of an octet**, and their running totals from the left. Apart from 0, these totals are the only values an octet of a mask can have:

| bit (from the left) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| place value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| total from the left | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |

<a id="b_2"></a>

## Masks and prefixes from /8 to /32

Usable hosts = 2ʰ − 2, where *h* is the number of host bits: you subtract the network address and the broadcast address. The **block size** is the step from one network to the next, in the octet where the mask ends; the **wildcard** (L55) is the mask with every bit flipped. Exceptions: a `/31` on point-to-point links uses both addresses ([16.6](../lezioni/L16_subnetting_2.md#l16_6)), and a `/32` indicates a single address. Explained in [15.3](../lezioni/L15_subnetting_1.md#l15_3), [15.6](../lezioni/L15_subnetting_1.md#l15_6), [16.2](../lezioni/L16_subnetting_2.md#l16_2), [55.3](../lezioni/L55_acl_standard.md#l55_3); tables [T-L15-01](../lezioni/L15_subnetting_1.md#t-l15-01), [T-L55-01](../lezioni/L55_acl_standard.md#t-l55-01).

| prefix | mask | wildcard | host bits | addresses | usable hosts | block size |
| --- | --- | --- | --- | --- | --- | --- |
| /8 | `255.0.0.0` | `0.255.255.255` | 24 | 16,777,216 | 16,777,214 | 1 in the first octet |
| /9 | `255.128.0.0` | `0.127.255.255` | 23 | 8,388,608 | 8,388,606 | 128 in the second octet |
| /10 | `255.192.0.0` | `0.63.255.255` | 22 | 4,194,304 | 4,194,302 | 64 in the second octet |
| /11 | `255.224.0.0` | `0.31.255.255` | 21 | 2,097,152 | 2,097,150 | 32 in the second octet |
| /12 | `255.240.0.0` | `0.15.255.255` | 20 | 1,048,576 | 1,048,574 | 16 in the second octet |
| /13 | `255.248.0.0` | `0.7.255.255` | 19 | 524,288 | 524,286 | 8 in the second octet |
| /14 | `255.252.0.0` | `0.3.255.255` | 18 | 262,144 | 262,142 | 4 in the second octet |
| /15 | `255.254.0.0` | `0.1.255.255` | 17 | 131,072 | 131,070 | 2 in the second octet |
| /16 | `255.255.0.0` | `0.0.255.255` | 16 | 65,536 | 65,534 | 1 in the second octet |
| /17 | `255.255.128.0` | `0.0.127.255` | 15 | 32,768 | 32,766 | 128 in the third octet |
| /18 | `255.255.192.0` | `0.0.63.255` | 14 | 16,384 | 16,382 | 64 in the third octet |
| /19 | `255.255.224.0` | `0.0.31.255` | 13 | 8,192 | 8,190 | 32 in the third octet |
| /20 | `255.255.240.0` | `0.0.15.255` | 12 | 4,096 | 4,094 | 16 in the third octet |
| /21 | `255.255.248.0` | `0.0.7.255` | 11 | 2,048 | 2,046 | 8 in the third octet |
| /22 | `255.255.252.0` | `0.0.3.255` | 10 | 1,024 | 1,022 | 4 in the third octet |
| /23 | `255.255.254.0` | `0.0.1.255` | 9 | 512 | 510 | 2 in the third octet |
| /24 | `255.255.255.0` | `0.0.0.255` | 8 | 256 | 254 | 1 in the third octet |
| /25 | `255.255.255.128` | `0.0.0.127` | 7 | 128 | 126 | 128 in the fourth octet |
| /26 | `255.255.255.192` | `0.0.0.63` | 6 | 64 | 62 | 64 in the fourth octet |
| /27 | `255.255.255.224` | `0.0.0.31` | 5 | 32 | 30 | 32 in the fourth octet |
| /28 | `255.255.255.240` | `0.0.0.15` | 4 | 16 | 14 | 16 in the fourth octet |
| /29 | `255.255.255.248` | `0.0.0.7` | 3 | 8 | 6 | 8 in the fourth octet |
| /30 | `255.255.255.252` | `0.0.0.3` | 2 | 4 | 2 | 4 in the fourth octet |
| /31 | `255.255.255.254` | `0.0.0.1` | 1 | 2 | 2 (point-to-point only) | 2 in the fourth octet |
| /32 | `255.255.255.255` | `0.0.0.0` | 0 | 1 | 1 (a single address) | 1 in the fourth octet |

<a id="b_3"></a>

## Dividing a /24

Borrowing *b* bits from a `/24` gives you 2ᵇ subnets. The last column lists where each subnet starts (the fourth octet): these are the multiples of the block size. Explained in [16.2](../lezioni/L16_subnetting_2.md#l16_2), [16.3](../lezioni/L16_subnetting_2.md#l16_3); table [T-L16-01](../lezioni/L16_subnetting_2.md#t-l16-01).

| borrowed bits | prefix | mask | subnets | addresses | hosts | the networks start at |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | /24 | `255.255.255.0` | 1 | 256 | 254 | 0 |
| 1 | /25 | `255.255.255.128` | 2 | 128 | 126 | 0, 128 |
| 2 | /26 | `255.255.255.192` | 4 | 64 | 62 | 0, 64, 128, 192 |
| 3 | /27 | `255.255.255.224` | 8 | 32 | 30 | 0, 32, 64, 96, 128, 160, 192, 224 |
| 4 | /28 | `255.255.255.240` | 16 | 16 | 14 | 0, 16, 32, 48, 64, 80, 96, 112, 128, 144, 160, 176, 192, 208, 224, 240 |
| 5 | /29 | `255.255.255.248` | 32 | 8 | 6 | 0, 8, 16, 24, … 248 |
| 6 | /30 | `255.255.255.252` | 64 | 4 | 2 | 0, 4, 8, 12, … 252 |

<a id="b_4"></a>

## Hexadecimal

One hex digit represents 4 bits (a *nibble*, place values 8 4 2 1); two digits make a byte. Explained in [5.3](../lezioni/L05_esadecimale.md#l05_3), [5.6](../lezioni/L05_esadecimale.md#l05_6); table [T-L05-01](../lezioni/L05_esadecimale.md#t-l05-01).

| decimal | binary | hexadecimal |  | decimal | binary | hexadecimal |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | `0000` | 0 |  | 8 | `1000` | 8 |
| 1 | `0001` | 1 |  | 9 | `1001` | 9 |
| 2 | `0010` | 2 |  | 10 | `1010` | A |
| 3 | `0011` | 3 |  | 11 | `1011` | B |
| 4 | `0100` | 4 |  | 12 | `1100` | C |
| 5 | `0101` | 5 |  | 13 | `1101` | D |
| 6 | `0110` | 6 |  | 14 | `1110` | E |
| 7 | `0111` | 7 |  | 15 | `1111` | F |

Values that come up often: `0xFF` = 255 = `11111111`; `0x80` = 128; `0x0A` = 10; `0xFFFF` = 65,535 (the highest value of an IPv6 group); `0x0800`, `0x0806`, `0x86DD`, and `0x8100` are the EtherTypes of IPv4, ARP, IPv6, and the 802.1Q tag ([11.3](../lezioni/L11_ethernet_frame_mac.md#l11_3), [28.3](../lezioni/L28_trunk.md#l28_3)).

<a id="b_5"></a>

## Ports and protocols

Port numbers go from 0 to 65535: **0–1023** well-known, **1024–49151** registered, **49152–65535** dynamic, the temporary ports used by clients ([22.2](../lezioni/L22_tcp_udp.md#l22_2)). The basic table is [T-L22-03](../lezioni/L22_tcp_udp.md#t-l22-03); the other rows come from the lessons indicated.

| service | port | transport | where |
| --- | --- | --- | --- |
| FTP (data / control) | 20 / 21 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| SSH | 22 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6) |
| Telnet | 23 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [25.6](../lezioni/L25_configurazione_base_ssh.md#l25_6) |
| SMTP (sending mail) | 25 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| TACACS+ | 49 | TCP | [54.4](../lezioni/L54_aaa.md#l54_4) |
| DNS | 53 | UDP (TCP for large responses) | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [44.3](../lezioni/L44_dns.md#l44_3) |
| DHCP (server / client) | 67 / 68 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [43.3](../lezioni/L43_dhcpv4.md#l43_3) |
| TFTP | 69 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [48.3](../lezioni/L48_configurazioni_software.md#l48_3) |
| HTTP | 80 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| POP3 | 110 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| NTP | 123 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [46.6](../lezioni/L46_syslog_ntp.md#l46_6) |
| IMAP | 143 | TCP | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| SNMP (queries / notifications: Traps and Informs) | 161 / 162 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [47.3](../lezioni/L47_snmp.md#l47_3) |
| BGP | 179 | TCP | [70.2](../lezioni/L70_bgp.md#l70_2) |
| HTTPS | 443 | TCP (UDP with HTTP/3) | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| IKE (IPsec), with NAT-T | 500 and 4500 | UDP | [59.5](../lezioni/L59_vpn_ipsec.md#l59_5) |
| Syslog | 514 | UDP | [22.5](../lezioni/L22_tcp_udp.md#l22_5), [46.4](../lezioni/L46_syslog_ntp.md#l46_4) |
| NETCONF | 830 | TCP (over SSH) | [74.8](../lezioni/L74_python_api.md#l74_8) |
| RADIUS (authentication / accounting) | 1812 / 1813 (old ports 1645 / 1646) | UDP | [54.4](../lezioni/L54_aaa.md#l54_4) |
| HSRP | 1985 (for IPv6 **2029**) | UDP | [42.3](../lezioni/L42_hsrp_vrrp.md#l42_3) |
| NetFlow (export, usual values) | 2055 or 9996 | UDP | [75.2](../lezioni/L75_osservare.md#l75_2), [75.8](../lezioni/L75_osservare.md#l75_8) |
| RDP (remote desktop) | 3389 | TCP (and UDP) | [22.5](../lezioni/L22_tcp_udp.md#l22_5) |
| CAPWAP (control / data) | 5246 / 5247 | UDP | [50.3](../lezioni/L50_architetture_wireless.md#l50_3) |

**Protocols carried directly inside IP** (with a protocol number, not a port): OSPF **89** ([39.3](../lezioni/L39_ospf.md#l39_3)), ESP **50** and AH **51** ([59.4](../lezioni/L59_vpn_ipsec.md#l59_4)), TCP **6** and UDP **17** ([59.4](../lezioni/L59_vpn_ipsec.md#l59_4)), VRRP **112** ([42.7](../lezioni/L42_hsrp_vrrp.md#l42_7)).

For the details on each port, see the sections cited: some rows apply only to the use described in the lesson (for example, the NetFlow port is not fixed; the router and the collector just have to use the same one).

<a id="b_6"></a>

## Administrative distances

When the prefix is the same, the router prefers the source with the **lowest** distance. A static route with a higher distance than the routing protocol's becomes a backup route (a *floating* static route, [37.7](../lezioni/L37_statiche_ipv4.md#l37_7)). Explained in [34.5](../lezioni/L34_router_decide.md#l34_5); table [T-L34-02](../lezioni/L34_router_decide.md#t-l34-02).

| source | administrative distance |
| --- | --- |
| Connected network (`C`, `L`) | 0 |
| Static route (`S`) | 1 |
| EIGRP summary route | 5 |
| External BGP (eBGP) | 20 |
| Internal EIGRP (`D`) | 90 |
| OSPF (`O`) | 110 |
| IS-IS (`i`) | 115 |
| RIP (`R`) | 120 |
| External EIGRP (`D EX`) | 170 |
| Internal BGP (iBGP) | 200 |
| Untrusted source: the route is never used | 255 |

<a id="b_7"></a>

## OSPF and STP costs

**OSPF:** cost = reference bandwidth ÷ interface bandwidth, with the decimal part dropped and a minimum of 1 ([39.5](../lezioni/L39_ospf.md#l39_5), [T-L39-02](../lezioni/L39_ospf.md#t-l39-02)). **STP:** fixed costs set by the standard; the “long” cost is 20,000,000,000 ÷ the speed in kbit/s ([30.5](../lezioni/L30_stp.md#l30_5), [T-L30-02](../lezioni/L30_stp.md#t-l30-02)). To find the cost of a path, add up the costs of the **outgoing** ports toward the destination (in STP, toward the root): the ports at the other end of the cables do not count. Which of the two STP tables a switch uses depends on the model and the version (the 2960 uses the short one; on the Catalyst 9000 it changes from one IOS XE version to another): `show spanning-tree summary` tells you, on the line *Pathcost method used*, and the table must be the same on all the switches.

| speed | OSPF, reference 100 Mbit/s (default) | OSPF, reference 10,000 Mbit/s | STP short (802.1D-1998) | STP long (802.1D-2004, 802.1t) |
| --- | --- | --- | --- | --- |
| 10 Mbit/s | 10 | 1000 | 100 | 2,000,000 |
| 100 Mbit/s | 1 | 100 | 19 | 200,000 |
| 1 Gbit/s | 1 | 10 | 4 | 20,000 |
| 10 Gbit/s | 1 | 1 | 2 | 2,000 |
| 25 Gbit/s | 1 | 1 | — | 800 |
| 40 Gbit/s | 1 | 1 | — | 500 |
| 100 Gbit/s | 1 | 1 | — | 200 |

Other STP numbers: default priority **32768** (plus the VLAN number, the *extended system ID*), which you can change in steps of **4096**; 802.1D timers: hello **2 s**, max age **20 s**, forward delay **15 s** ([30.4](../lezioni/L30_stp.md#l30_4), [30.7](../lezioni/L30_stp.md#l30_7)).

<a id="b_8"></a>

## Syslog levels

The **lower** the number, the more serious the message. `logging trap 4` (or `warnings`) sends levels 0 to 4. To remember them in order: “**E**very **A**wesome **C**isco **E**ngineer **W**ill **N**eed **I**ce cream **D**aily”. Explained in [46.3](../lezioni/L46_syslog_ntp.md#l46_3), [46.4](../lezioni/L46_syslog_ntp.md#l46_4); table [T-L46-03](../lezioni/L46_syslog_ntp.md#t-l46-03).

| level | IOS keyword | meaning |
| --- | --- | --- |
| 0 | `emergencies` | the system is unusable |
| 1 | `alerts` | immediate action is needed |
| 2 | `critical` | critical condition |
| 3 | `errors` | error |
| 4 | `warnings` | warning |
| 5 | `notifications` | normal but significant event |
| 6 | `informational` | information |
| 7 | `debugging` | details for diagnosis |

<a id="b_9"></a>

## Special IPv4 addresses

Explained in [14.3](../lezioni/L14_indirizzi_speciali.md#l14_3), [14.4](../lezioni/L14_indirizzi_speciali.md#l14_4), [14.6](../lezioni/L14_indirizzi_speciali.md#l14_6); tables [T-L14-01](../lezioni/L14_indirizzi_speciali.md#t-l14-01), [T-L14-02](../lezioni/L14_indirizzi_speciali.md#t-l14-02). The first and last addresses are calculated.

| block | from | to | addresses | meaning |
| --- | --- | --- | --- | --- |
| `10.0.0.0/8` | 10.0.0.0 | 10.255.255.255 | 16,777,216 | private (RFC 1918) |
| `172.16.0.0/12` | 172.16.0.0 | 172.31.255.255 | 1,048,576 | private (RFC 1918) |
| `192.168.0.0/16` | 192.168.0.0 | 192.168.255.255 | 65,536 | private (RFC 1918) |
| `100.64.0.0/10` | 100.64.0.0 | 100.127.255.255 | 4,194,304 | shared address space for providers (CGNAT) |
| `127.0.0.0/8` | 127.0.0.0 | 127.255.255.255 | 16,777,216 | loopback, “myself” |
| `169.254.0.0/16` | 169.254.0.0 | 169.254.255.255 | 65,536 | link-local (APIPA): the client did not receive an address |
| `192.0.2.0/24` | 192.0.2.0 | 192.0.2.255 | 256 | documentation |
| `198.51.100.0/24` | 198.51.100.0 | 198.51.100.255 | 256 | documentation |
| `203.0.113.0/24` | 203.0.113.0 | 203.0.113.255 | 256 | documentation |
| `224.0.0.0/4` | 224.0.0.0 | 239.255.255.255 | 268,435,456 | multicast |

Single addresses: `0.0.0.0` “no address” (or, as `0.0.0.0/0`, “any destination”); `255.255.255.255` limited broadcast, which does not cross routers. Historical classes, which today you only need to recognize: A 1–126, B 128–191, C 192–223, D (multicast) 224–239, E 240–255 in the first octet ([14.6](../lezioni/L14_indirizzi_speciali.md#l14_6)).

**IPv4 multicast addresses you will see in this book:** `224.0.0.5` all OSPF routers, `224.0.0.6` DR and BDR ([39.3](../lezioni/L39_ospf.md#l39_3), [40.3](../lezioni/L40_ospf_reti.md#l40_3)); `224.0.0.2` HSRP v1, `224.0.0.102` HSRP v2 and GLBP, `224.0.0.18` VRRP ([T-L42-04](../lezioni/L42_hsrp_vrrp.md#t-l42-04)).

<a id="b_10"></a>

## Special IPv6 addresses

Explained in [18.5](../lezioni/L18_ipv6.md#l18_5), [19.2](../lezioni/L19_ipv6_prefissi.md#l19_2), and [21.6](../lezioni/L21_icmp_ping_traceroute.md#l21_6); table [T-L18-02](../lezioni/L18_ipv6.md#t-l18-02).

| type | prefix | notes |
| --- | --- | --- |
| Global unicast (GUA) | `2000::/3` | starts with 2 or 3; reachable from the Internet |
| Unique local (ULA) | `fc00::/7` | in practice fd; only inside the organization |
| Link-local | `fe80::/10` | always present on every IPv6 interface; does not cross routers |
| Multicast | `ff00::/8` | a group of recipients; replaces broadcast |
| Loopback | `::1/128` | “myself” |
| Unspecified | `::/128` | “no address” |
| Documentation | `2001:db8::/32` | examples and books |

**IPv6 multicast addresses you will see in this book:** `ff02::1` all nodes, `ff02::2` all routers ([18.5](../lezioni/L18_ipv6.md#l18_5)); `ff02::5` all OSPFv3 routers, `ff02::6` DR and BDR ([41.3](../lezioni/L41_ospfv3.md#l41_3)); `ff02::66` HSRP for IPv6 ([42.3](../lezioni/L42_hsrp_vrrp.md#l42_3)); `ff02::1:ffXX:XXXX` solicited-node multicast, with the last 24 bits of the address ([21.6](../lezioni/L21_icmp_ping_traceroute.md#l21_6)).

**How many `/64` networks fit** in a shorter prefix: 2^(64 − prefix length).

| prefix | /64 networks |
| --- | --- |
| /48 | 65,536 |
| /52 | 4,096 |
| /56 | 256 |
| /60 | 16 |
| /64 | 1 |

<a id="b_11"></a>

## ICMP messages and useful numbers

Explained in [21.2](../lezioni/L21_icmp_ping_traceroute.md#l21_2), [21.6](../lezioni/L21_icmp_ping_traceroute.md#l21_6); tables [T-L21-01](../lezioni/L21_icmp_ping_traceroute.md#t-l21-01) and [T-L21-03](../lezioni/L21_icmp_ping_traceroute.md#t-l21-03).

| ICMP (IPv4) | type |  | ICMPv6 (Neighbor Discovery) | type |
| --- | --- | --- | --- | --- |
| Echo Reply | 0 |  | Router Solicitation (RS) | 133 |
| Destination Unreachable | 3 |  | Router Advertisement (RA) | 134 |
| Redirect | 5 |  | Neighbor Solicitation (NS) | 135 |
| Echo Request | 8 |  | Neighbor Advertisement (NA) | 136 |
| Time Exceeded | 11 |  | Redirect | 137 |

For ping, ICMPv6 uses Echo Request **128** and Echo Reply **129** ([21.2](../lezioni/L21_icmp_ping_traceroute.md#l21_2)).

**Other ranges to recognize:**

| what | values | where |
| --- | --- | --- |
| VLANs | 0 and 4095 reserved; 1 default; 2–1001 normal; 1002–1005 reserved; 1006–4094 extended | [27.3](../lezioni/L27_vlan.md#l27_3), [T-L27-01](../lezioni/L27_vlan.md#t-l27-01) |
| Numbered ACLs | standard 1–99 and 1300–1999; extended 100–199 and 2000–2699 | [55.4](../lezioni/L55_acl_standard.md#l55_4), [56.4](../lezioni/L56_acl_estese.md#l56_4) |
| BGP ASNs | 1–64495 public (with a few reserved); 64496–64511 documentation; 64512–65534 private; 65535 reserved; above 65535, 32-bit ASNs | [70.2](../lezioni/L70_bgp.md#l70_2), [T-L70-01](../lezioni/L70_bgp.md#t-l70-01) |
| FHRP virtual MAC addresses | HSRP v1 `0000.0c07.acXX`, v2 `0000.0c9f.fXXX`; VRRP `0000.5e00.01XX`; GLBP `0007.b400.XXYY` | [T-L42-04](../lezioni/L42_hsrp_vrrp.md#t-l42-04) |
| FHRP timers | HSRP hello 3 s, hold 10 s; VRRP advertisement every 1 s; default priority 100 (in HSRP you choose from 1 to 255) | [T-L42-04](../lezioni/L42_hsrp_vrrp.md#t-l42-04) |
| EtherType | IPv4 `0x0800`, ARP `0x0806`, IPv6 `0x86DD`, 802.1Q tag `0x8100` | [11.3](../lezioni/L11_ethernet_frame_mac.md#l11_3) |

<a id="b_12"></a>

## Cables, fiber, and modules

Explained in [6.4](../lezioni/L06_velocita_e_misure.md#l06_4), [9.3](../lezioni/L09_rame.md#l09_3), [9.4](../lezioni/L09_rame.md#l09_4), [9.5](../lezioni/L09_rame.md#l09_5), [10.3](../lezioni/L10_fibra_e_moduli.md#l10_3), [10.4](../lezioni/L10_fibra_e_moduli.md#l10_4), [10.6](../lezioni/L10_fibra_e_moduli.md#l10_6); tables [T-L06-01](../lezioni/L06_velocita_e_misure.md#t-l06-01), [T-L09-01](../lezioni/L09_rame.md#t-l09-01), [T-L09-02](../lezioni/L09_rame.md#t-l09-02), [T-L10-02](../lezioni/L10_fibra_e_moduli.md#t-l10-02), [T-L10-03](../lezioni/L10_fibra_e_moduli.md#t-l10-03). The fiber distances are approximate.

| copper category | typical speed | maximum distance |
| --- | --- | --- |
| Cat5e | 1 Gbit/s | 100 m |
| Cat6 | 1 Gbit/s; 10 Gbit/s over short distances | 100 m at 1 Gbit/s; about 55 m at 10 Gbit/s |
| Cat6a | 10 Gbit/s | 100 m |
| Cat8 | 25 and 40 Gbit/s | 30 m |

| pin | T568A | T568B |
| --- | --- | --- |
| 1 | white-green | white-orange |
| 2 | green | orange |
| 3 | white-orange | white-green |
| 4 | blue | blue |
| 5 | white-blue | white-blue |
| 6 | orange | green |
| 7 | white-brown | white-brown |
| 8 | brown | brown |

A cable with the same sequence at both ends is **straight-through**; with T568A at one end and T568B at the other, it is a **crossover** cable. Today almost all ports adapt by themselves (Auto-MDIX, [9.5](../lezioni/L09_rame.md#l09_5)).

| fiber standard | speed | fiber | approximate distance |
| --- | --- | --- | --- |
| 1000BASE-SX | 1 Gbit/s | multimode | about 550 m (on OM2; more on OM3 and OM4) |
| 1000BASE-LX | 1 Gbit/s | single-mode (normal use); also multimode | 5 km on single-mode (10 km in the LX10 variant and in Cisco LX/LH modules); about 550 m on multimode |
| 10GBASE-SR | 10 Gbit/s | multimode | 300 m on OM3, 400 m on OM4 |
| 10GBASE-LR | 10 Gbit/s | single-mode | 10 km |
| 10GBASE-ER | 10 Gbit/s | single-mode | 40 km |

| module | typical speed |
| --- | --- |
| SFP (*Small Form-factor Pluggable*) | 1 Gbit/s |
| SFP+ | 10 Gbit/s |
| SFP28 | 25 Gbit/s |
| QSFP+ (*Quad SFP*) | 40 Gbit/s |
| QSFP28 | 100 Gbit/s |

**Multimode** fiber: 50 µm core (62.5 in older fibers), light at 850 nm, aqua or orange jacket, distances up to about 1 km. **Single-mode**: core of about 9 µm, laser at 1310 or 1550 nm, yellow jacket, from a few km to tens of km ([T-L10-01](../lezioni/L10_fibra_e_moduli.md#t-l10-01)).

<a id="b_13"></a>

## Wi-Fi: bands, channels, signal

Explained in [49.4](../lezioni/L49_wifi_radio.md#l49_4), [49.5](../lezioni/L49_wifi_radio.md#l49_5), [49.8](../lezioni/L49_wifi_radio.md#l49_8), [51.3](../lezioni/L51_sicurezza_wifi.md#l51_3); tables [T-L49-03](../lezioni/L49_wifi_radio.md#t-l49-03), [T-L49-04](../lezioni/L49_wifi_radio.md#t-l49-04), [T-L49-06](../lezioni/L49_wifi_radio.md#t-l49-06), [T-L49-07](../lezioni/L49_wifi_radio.md#t-l49-07), [T-L51-01](../lezioni/L51_sicurezza_wifi.md#t-l51-01).

**2.4 GHz channels (Europe).** The centers are 5 MHz apart: center = 2,407 + 5 × channel (MHz). A channel is about 20–22 MHz wide, so it overlaps its neighbors: the recommended plan, and the exam answer, is **1, 6, and 11**, three channels that do not overlap each other.

| channel | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| center (MHz) | 2,412 | 2,417 | 2,422 | 2,427 | 2,432 | 2,437 | 2,442 | 2,447 | 2,452 | 2,457 | 2,462 | 2,467 | 2,472 |

|  | 2.4 GHz | 5 GHz | 6 GHz |
| --- | --- | --- | --- |
| 20 MHz channels (Europe) | 13, but only 3 separate ones in the recommended plan (1, 6, 11) | about 19, all separate | 24 (lower part) |
| Range and obstacles | best | medium | the shortest range |
| Crowding | very high (neighbors, Bluetooth, microwave ovens) | medium | low |

**dBm:** dBm = 10 × log₁₀(power in mW). Every +3 dB doubles the power; every +10 dB multiplies it by 10.

| power | dBm (rounded) |
| --- | --- |
| 1,000 mW | 30 |
| 200 mW | 23 |
| 100 mW | 20 |
| 50 mW | 17 |
| 25 mW | 14 |
| 10 mW | 10 |
| 2 mW | 3 |
| 1 mW | 0 |
| 0.001 mW | −30 |
| 0.000001 mW | −60 |
| 0.0000001 mW | −70 |

| RSSI | rating | SNR | rating |
| --- | --- | --- | --- |
| from −30 to −50 dBm | excellent | over 40 dB | excellent |
| down to −67 dBm | good, even for voice and video | 25 dB or more | good, even for voice and video |
| down to −70 dBm | enough for browsing and email | 15–25 dB | enough for data |
| −80 dBm | poor: slow, drops | below 15 dB | poor |
| −90 dBm | almost unusable | below 10 dB | unusable |

| standard | name | bands | theoretical maximum speed |
| --- | --- | --- | --- |
| 802.11 | — | 2.4 GHz | 2 Mbit/s |
| 802.11b | — | 2.4 GHz | 11 Mbit/s |
| 802.11a | — | 5 GHz | 54 Mbit/s |
| 802.11g | — | 2.4 GHz | 54 Mbit/s |
| 802.11n | Wi-Fi 4 | 2.4 and 5 GHz | 600 Mbit/s |
| 802.11ac | Wi-Fi 5 | 5 GHz | about 6.9 Gbit/s |
| 802.11ax | Wi-Fi 6 | 2.4 and 5 GHz | about 9.6 Gbit/s |
| 802.11ax at 6 GHz | Wi-Fi 6E | 6 GHz (in addition to 2.4 and 5) | about 9.6 Gbit/s |
| 802.11be | Wi-Fi 7 | 2.4, 5, and 6 GHz | about 46 Gbit/s (calculated with 16 radio streams: real products stop far short of this) |

| security | encryption | Personal authentication | used today? |
| --- | --- | --- | --- |
| WEP | RC4, 24-bit IV | fixed shared key | No, never: it can be broken in minutes |
| WPA | TKIP (based on RC4) | PSK | No: outdated |
| WPA2 | AES-CCMP | PSK | Yes, with a strong password |
| WPA3 | AES-CCMP or AES-GCMP | SAE | Yes, it is the preferred choice |

<a id="b_14"></a>

## PoE

The switch (PSE) reserves more power than the amount guaranteed at the device (PD): the difference is lost in the cable. Explained in [29.5](../lezioni/L29_bordo_rete.md#l29_5); tables [T-L29-02](../lezioni/L29_bordo_rete.md#t-l29-02), [T-L29-03](../lezioni/L29_bordo_rete.md#t-l29-03). **Packet Tracer:** the 2960 has no PoE.

| standard | common name | type | at the port (PSE) | at the device (PD) | pairs |
| --- | --- | --- | --- | --- | --- |
| IEEE 802.3af (2003) | PoE | 1 | 15.4 W | 12.95 W | 2 |
| IEEE 802.3at (2009) | PoE+ | 2 | 30 W | 25.5 W | 2 |
| IEEE 802.3bt (2018) | PoE++, 4PPoE | 3 | 60 W | 51 W | 2 or 4 (4 above 30 W) |
| IEEE 802.3bt (2018) | PoE++, 4PPoE | 4 | 90 W | 71.3 W | 4 |

| class | reserved by the switch | maximum at the device | standard |
| --- | --- | --- | --- |
| 0 | 15.4 W | 12.95 W | 802.3af |
| 1 | 4.0 W | 3.84 W | 802.3af |
| 2 | 7.0 W | 6.49 W | 802.3af |
| 3 | 15.4 W | 12.95 W | 802.3af |
| 4 | 30 W | 25.5 W | 802.3at |
| 5 | 45 W | 40 W | 802.3bt |
| 6 | 60 W | 51 W | 802.3bt |
| 7 | 75 W | 62 W | 802.3bt |
| 8 | 90 W | 71.3 W | 802.3bt |

<a id="b_15"></a>

## DSCP

The DSCP is in the first 6 bits of the ToS byte in the IP header. Rules for working out the values: **CSn = 8 × n**; **AFxy = 8x + 2y** (x = class, y = drop precedence). Explained in [71.4](../lezioni/L71_qos.md#l71_4); table [T-L71-02](../lezioni/L71_qos.md#t-l71-02).

| name | DSCP | bits | typical use |
| --- | --- | --- | --- |
| EF | 46 | `101110` | voice |
| AF41 | 34 | `100010` | video calls |
| AF31 | 26 | `011010` | important applications |
| AF21 | 18 | `010010` | transactional data |
| AF11 | 10 | `001010` | large transfers |
| CS6 | 48 | `110000` | routing protocols, such as OSPF |
| CS3 | 24 | `011000` | call signaling |
| CS1 | 8 | `001000` | scavenger traffic, which matters least of all |
| BE | 0 | `000000` | everything else: the default value |

On switches you will also see the 802.1Q **CoS**, from 0 to 7, with voice at **5** ([71.4](../lezioni/L71_qos.md#l71_4)).

---

[← Appendix A · Glossary](A_glossario.md) · [Contents](../README.md#contents) · [Appendix C · IOS commands by task →](C_comandi.md)
