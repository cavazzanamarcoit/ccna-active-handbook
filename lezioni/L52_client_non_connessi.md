<a id="l52"></a>
# Lesson 52 · Clients that won't connect

*Part VII · Without wires*

| | |
| --- | --- |
| **Time** | About two hours, including the lab. The natural place for a break is after section 52.4. |
| **You need** | A notebook, your computer, and Packet Tracer. |
| **Before this lesson** | [L23 The client: configuring and checking](L23_client.md) (parameters and checklist) and [L51 Wi-Fi security](L51_sicurezza_wifi.md). |
| **CCNA v2.0 exam** | 1.6: verify and troubleshoot wired and wireless client connectivity on Windows, macOS, and Linux. |

**By the end of this lesson, you will be able to:**

1. follow a **decision tree** that starts at the connection and ends at DNS, for wired and wireless clients;
2. read the Wi-Fi status on **Windows** (`netsh wlan`), **macOS** (the Option-click menu, `wdutil`), and **Linux** (`nmcli`, `iw`);
3. tell apart a **signal** problem, a **credentials** problem, a **wrong network** problem, and an **address** problem;
4. set the SSID and the **security** type on a client;
5. work out from the symptom whether the fault is in the **client**, the **port**, or the **network**.

---

<a id="l52_1"></a>
## 52.1 Five people, one message: “The Internet isn't working”

The garage can wait today. A network consultant, a friend of the technician, runs the network at **Ponte Vecchio Coworking** (a fictional case) and asks you to come along one Monday morning. By half past nine, there are already five problem reports.

<a id="t-l52-01"></a>
**Table 52.1 · T-L52-01** · the five reports

| Who | Computer | What they say |
| --- | --- | --- |
| **Elena** | Windows, cable | “I moved to another desk and now nothing works.” |
| **Davide** | Mac, Wi-Fi | “It's incredibly slow in the small room at the back. At the front desk it's fine.” |
| **Chiara** | Linux, Wi-Fi | “It worked on Friday. Today it won't connect at all.” |
| **Marco** | Windows, Wi-Fi | “The Internet works, but the printer has disappeared.” |
| **Sofia** | Mac, Wi-Fi | “I can browse, but the drawings archive won't let me in.” |

The coworking network is simple.

<a id="t-l52-02"></a>
**Table 52.2 · T-L52-02** · the coworking network

| Network | VLAN | Addresses | Gateway | How you get in |
| --- | --- | --- | --- | --- |
| Members, cable and `Ponte-Members` | 10 | `10.20.10.0/24` | `10.20.10.1` | Wi-Fi: WPA2-Enterprise, one account per person |
| Guests, `Ponte-Guest` | 20 | `10.20.20.0/24` | `10.20.20.1` | WPA2-Personal, new password every Monday |

The printer (`10.20.10.21`) and the file archive (`10.20.10.20`) are on the members' network. From the guest network you can reach **only** the Internet.

<a id="l52_p"></a>
### Take a guess

<a id="p-l52-01"></a>
**Take a guess · P-L52-01** · *prediction*

Marco can browse the web but cannot find the printer. Where do you start?

- **A.** I reinstall the printer driver.
- **B.** I restart the access point.
- **C.** I check which Wi-Fi network he is connected to.
- **D.** I change the DNS server.

<a id="p-l52-02"></a>
**Take a guess · P-L52-02** · *prediction*

Chiara cannot connect to the guest network; the person sitting next to her can. What is the most likely explanation?

- **A.** The access point is faulty.
- **B.** Her computer is using an old password.
- **C.** The DHCP server has run out of addresses.
- **D.** The DNS server is not responding.

You will find the answers in sections 52.5 and 52.6.

<a id="l52_r"></a>
### What you need to know already

<a id="r-l52-01"></a>
**Quick check · R-L52-01**

Which four parameters do you read on a client, and what does a `169.254.x.x` address tell you?

<details>
<summary>Feedback</summary>

Address, mask, gateway, DNS. `169.254` means that **DHCP did not answer**. Reread [23.2 in L23](L23_client.md#l23_2) and [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

</details>

<a id="r-l52-02"></a>
**Quick check · R-L52-02**

Signal −67 dBm, noise −92 dBm. What is the SNR, and how good is it?

<details>
<summary>Feedback</summary>

−67 − (−92) = **25 dB**: this is the recommended threshold for voice and video. Reread [49.4 in L49](L49_wifi_radio.md#l49_4).

</details>

<a id="r-l52-03"></a>
**Quick check · R-L52-03**

On a protected Wi-Fi network, which comes first: authentication or DHCP?

<details>
<summary>Feedback</summary>

**Authentication**. If a client has received an address, the password was right. Reread [51.5 in L51](L51_sicurezza_wifi.md#l51_5).

</details>

---

<a id="l52_2"></a>
## 52.2 The tree: where the chain stops

In L23 you learned the checklist **from the parameters to ping**. It started with a client that was already connected. Today we add what comes before that: **the connection**. For a cable, it is a single question: “Is the port up?” For Wi-Fi, there are four steps, always in the same order:

**I see the network → I get into the network → the signal is good → it is the right network**

Only then come the address, the gateway, and DNS, which are the same for cable and Wi-Fi. If they all respond, the network has done its part, and you look at the **service** that is failing. Every step that succeeds proves that the path **works** up to that point: if the gateway replies to ping, the cable is connected, or the Wi-Fi password was right.

With Wi-Fi, however, two questions stay open even when everything responds. Is the signal **good**? Is it the **right** network? You can browse the web with a terrible signal, or from the wrong network.

<a id="f-l52-01"></a>
**Figure 52.1**

![Decision tree. For a cable, you check the port light. For Wi-Fi, you check, in order, whether the network is visible, authentication, signal quality, and whether it is the right network. Then, for both, IP address, gateway, external address, and DNS. If everything responds, the problem is in the service.](../figure/L52/F-L52-01.svg)

The client decision tree: two branches, cable and Wi-Fi, that join at the IP address. The names mark the point where each of the five cases stops.

<a id="t-l52-03"></a>
**Table 52.3 · T-L52-03** · symptom, step, suspects

| What you see | Step | First suspects |
| --- | --- | --- |
| Cable plugged in, no light | connection | cable, wall jack not connected, port turned off (`shutdown`) |
| The SSID does not appear | I see the network | too far away; band or channel not supported; AP off; hidden name |
| It appears, but asks for the password again or gives an error | I get in | old password, unsupported security type, disabled account |
| Connected, but slow and choppy | signal | low RSSI, low SNR, crowded channel |
| Connected, Internet works, internal resources do not | right network | wrong SSID, and therefore wrong VLAN |
| `169.254.x.x` (on Linux, usually **no** IPv4 address) | address | the port's VLAN, DHCP server down or out of free addresses |
| Ping to an IP address works, names do not | DNS | DNS server wrong or unreachable |
| Everything responds, but one service rejects only this client | service | account permissions; a list of allowed addresses that no longer includes the client |

> **Watch out · Linux without DHCP.** If DHCP does not answer, Windows and macOS give themselves a `169.254` address. Many Linux distributions, which use NetworkManager, usually do not: after about 45 seconds the connection is reported as **failed** (it stays active only if the network provides an IPv6 address), and `ip addr` shows no `inet` line (`inet6` is IPv6 and does not count). The meaning is the same: DHCP did not answer.

> **On the exam.** Before you read the options, find the **last step that succeeded**. If the chain breaks, the fault is right after that step. If instead the chain reaches the end but is slow, or only the internal resources are missing, check the signal and the SSID again. A client with a valid address does not have a password problem; a client with `169.254` does not have a DNS problem (yet).

<a id="q-l52-01"></a>
**Stop and try · Q-L52-01** · *put in order*

Put the checks in the order of the tree, for a Wi-Fi client.

- **A.** Does the gateway reply to ping?
- **B.** Does authentication succeed?
- **C.** Does a name resolve?
- **D.** Does the SSID appear in the list?
- **E.** Is the address on the right network?

<details>
<summary>Feedback</summary>

**Correct order: D, B, E, A, C.** First the connection (seeing the network, getting in), then the address, then the gateway, and DNS last.

</details>

---

<a id="l52_3"></a>
## 52.3 The tools: reading Wi-Fi on the three systems

You already know the IP commands from L23. These read the **wireless** part. They only read information and change nothing, except where noted.

<a id="t-l52-04"></a>
**Table 52.4 · T-L52-04** · the Wi-Fi part on the three systems

| What you are looking for | Windows | macOS | Linux |
| --- | --- | --- | --- |
| Current network, signal, and channel | `netsh wlan show interfaces` | **Option**-click the Wi-Fi icon; `sudo wdutil info` | `iw dev wlp2s0 link`; `nmcli dev status` |
| Visible networks | `netsh wlan show networks mode=bssid` | Wi-Fi icon in the menu bar → *Other Networks* | `nmcli dev wifi` |
| Saved networks | `netsh wlan show profiles` | *System Settings → Wi-Fi → Advanced* | `nmcli connection show` |
| Connection history | `netsh wlan show wlanreport` (as administrator) | *Wireless Diagnostics* (creates a report) | `journalctl -u NetworkManager` |
| **Forgetting** a network (this changes the settings) | `netsh wlan delete profile name="NAME"` | *System Settings → Wi-Fi → Details → Forget This Network* | `nmcli connection delete "NAME"` |

Three warnings, because these tools change often:

- **Windows 11**, in recent versions (from 24H2), may refuse `netsh wlan` while **location services** are off: the names of nearby networks reveal where you are. The message says that network shell commands “need location permission”, and it ends with an error 5 that talks about administrator privileges. Do not be fooled: the first thing to do is turn on location, in *Settings → Privacy & security → Location* (for desktop apps too).
- **macOS** used to have the `airport` command, which you will still find in many guides. In recent versions (from Sonoma 14.4) it is deprecated: it may no longer show the connection data, or it may be missing altogether. `wdutil` partly replaces it, and it may hide the network name and the BSSID behind the text `<redacted>`. To read them, use the menu with the **Option** key.
- **Linux**: the interface name (`wlp2s0`, `wlan0`) differs from one computer to another. You can find it with `nmcli dev status`.

**Setting the SSID and security by hand.** Usually you just pick the network from the list: the client recognizes the security type from the beacon, the access point's periodic announcement (L50). You do it by hand for a hidden network, or to set up a network in advance. You need the **exact name** (including uppercase and lowercase letters), the **security type**, and the **credentials**:

- **Windows:** *Settings → Network & internet → Wi-Fi → Manage known networks → Add network*;
- **macOS:** Wi-Fi menu → *Other Networks → Other…*, then the *Security* menu;
- **Linux**, for a Personal network and for an Enterprise one (replace `wlp2s0` with the name of your interface):

```text
nmcli --ask dev wifi connect "Ponte-Guest"

nmcli connection add type wifi ifname wlp2s0 con-name Members ssid "Ponte-Members" \
  wifi-sec.key-mgmt wpa-eap 802-1x.eap peap 802-1x.phase2-auth mschapv2 \
  802-1x.identity chiara 802-1x.system-ca-certs yes \
  802-1x.domain-suffix-match radius.pontevecchio.example
nmcli --ask connection up Members
```

`--ask` makes the command prompt you for the password, so it does not stay in the command history. The last two 802.1X settings check the **certificate** and the name of the RADIUS server (L51). If the certificate is signed by the company's own internal authority, point to its file with `802-1x.ca-cert` and set `802-1x.system-ca-certs no`: on some distributions, with `yes`, your file would be ignored.

**Checking the security already configured.** If a client refuses a network that the others are using, compare the security type of the saved profile with that of the network. On **Windows**, `netsh wlan show profile name="NAME"` shows it, and `netsh wlan show drivers` lists the types that the network card **can** use (including WPA3, if supported). On **Linux**, use `nmcli connection show "NAME"` and look for the line `802-11-wireless-security.key-mgmt`: `wpa-psk` is Personal (WPA2, and also WPA3 if the card supports it), `sae` is WPA3-Personal **only**, and `wpa-eap` is Enterprise. On **macOS**, you can read the security of the current connection in the Option-click menu.

<a id="q-l52-02"></a>
**Stop and try · Q-L52-02** · *single choice*

On a recent Mac, you want to read the network name, BSSID, channel, RSSI, and noise. Which method is the most reliable?

- **A.** The `airport -I` command.
- **B.** Holding down Option and clicking the Wi-Fi icon.
- **C.** The `netsh wlan show interfaces` command.
- **D.** The `arp -a` command.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** You find it in old guides; in recent versions of macOS it is deprecated, and it may no longer show this data.
- **B.** Correct: the extended menu shows all these values.
- **C.** It is a Windows command.
- **D.** `arp` shows which MAC address goes with each neighbor's IP address, not the radio.

</details>

---

<a id="l52_4"></a>
## 52.4 Elena and Davide: the connection

<a id="es-l52-01"></a>
**Worked example · ES-L52-01** · Elena has moved to another desk

Elena uses a **cable**. Follow the tree.

1. **Is the light on?** Yes, on the laptop and on the wall jack. The cable and the port give a link.
2. **Does she have an address on the right network?** `ipconfig` shows `169.254.211.40`, mask `255.255.0.0`, no gateway. DHCP did not answer.
3. **Is it her computer's fault?** A quick test: with the same cable, the consultant's laptop shows the same symptom. At the old desk, Elena's laptop works. The fault **stays with the wall jack**; it does not follow the computer.
4. **What is behind the wall jack?** The label leads you to the switch port.

```text
SW-PONTE# show interfaces gigabitEthernet1/0/14 switchport
Name: Gi1/0/14
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
…
Access Mode VLAN: 998 (PARKING)
```

The port was unused and sat in the parking VLAN (L29): it was up, but on a network with no DHCP server. The consultant makes the fix:

```text
SW-PONTE(config)# interface gigabitEthernet1/0/14
SW-PONTE(config-if)# switchport access vlan 10
```

Elena unplugs the cable, plugs it back in, and receives `10.20.10.57`.

**The reasoning in brief:** a link light that is on, together with a `169.254` address, points to the **VLAN** or to **DHCP**. If the problem stays with the wall jack, it is the port; if it follows the computer, it is the computer; if it affects everyone, it is the server.

> **Common mistake · Entering an address by hand to “fix” a 169.254.** Typing `10.20.10.57` into Elena's PC would have solved nothing: her port would still have been in another VLAN, and the gateway still unreachable. On top of that, the manual address would have stayed there, causing trouble the next day.

Now Davide. In the small room at the back, his Mac is connected but very slow. From the terminal (values shortened):

```text
$ sudo wdutil info
WIFI
    Interface Name       : en0
    Power                : On [On]
    SSID                 : <redacted>
    BSSID                : <redacted>
    RSSI                 : -81 dBm
    Noise                : -90 dBm
    Tx Rate              : 17.2 Mbps
    Security             : WPA2 Enterprise
    PHY Mode             : 11ax
    Channel              : 2g11/20
```

`2g11/20` means 2.4 GHz band, channel 11, width 20 MHz.

<a id="cg-l52-01"></a>
**Guided case · CG-L52-01** · Davide's small room

1. Is Davide authenticated? **____**. The proof is the **____** line, together with the fact that he is associated and can browse.
2. SNR = −81 − (**____**) = **____** dB. Verdict: **____**.
3. Band: **____** GHz. At the front desk, the same Mac measures −52 dBm: there, the signal is stronger by **____** dB.
4. Does the password have anything to do with it? **____**. DNS? **____**.
5. Immediate fix: **____**. Permanent fix: **____**.

<details>
<summary>Feedback</summary>

1. **Yes**. The line **Security: WPA2 Enterprise** tells you which security the connection uses, and a client that can browse has passed authentication.
2. −81 − (**−90**) = **9** dB: **unusable**, or almost. The noise is a little high, but the main problem is the **weak signal**.
3. **2.4** GHz band. −52 − (−81) = **29 dB** more at the front desk: almost 800 times the power.
4. **No** and **no**: the chain reaches the end, but its first stretch is terrible. The *Tx Rate* of 17.2 Mbps confirms that the client and the AP are using a slow modulation.
5. Right away: **move**, or use the small room's **cable** if there is one. Permanent: an **access point closer** to the small room, installed after a site survey (L49). Turning the AP's power up to the maximum helps very little: the Mac has to be able to **reply**, and its own power does not change.

</details>

<a id="q-l52-03"></a>
**Stop and try · Q-L52-03** · *single choice*

A wired PC has its link light on and a `169.254.x.x` address. The PCs nearby, on the other wall jacks, work. What is the most likely cause?

- **A.** The DHCP server is off.
- **B.** The cable is cut.
- **C.** The switch port is in the wrong VLAN.
- **D.** DNS is misconfigured.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Sooner or later, the PCs nearby would be affected too.
- **B.** With a cut cable, the light would stay off.
- **C.** Correct: the link works, DHCP does not, and only on that wall jack.
- **D.** DNS comes into play after the address, and it does not cause a `169.254`.

</details>

> **Break.** If you need one, stop here. When you start again, repeat the four Wi-Fi steps that come before the IP address.

---

<a id="l52_5"></a>
## 52.5 Chiara: Friday's password

Chiara can see `Ponte-Guest` and the signal is excellent, but the connection drops after a few seconds.

```text
$ nmcli dev wifi
IN-USE  BSSID              SSID           MODE   CHAN  RATE        SIGNAL  BARS  SECURITY
        00:00:5E:00:53:A1  Ponte-Members  Infra  36    540 Mbit/s  82      ▂▄▆█  WPA2 802.1X
        00:00:5E:00:53:A2  Ponte-Guest    Infra  36    540 Mbit/s  82      ▂▄▆█  WPA2

$ nmcli connection up "Ponte-Guest"
Error: Connection activation failed: Secrets were required, but not provided.

$ journalctl -u wpa_supplicant --since "5 minutes ago"
… wlp2s0: WPA: 4-Way Handshake failed - pre-shared key may be incorrect
… wlp2s0: CTRL-EVENT-SSID-TEMP-DISABLED id=0 ssid="Ponte-Guest" auth_failures=1 … reason=WRONG_KEY
```

Take your time reading it.

- `nmcli dev wifi`: the network **is visible**, and the signal is 82. Watch out: here `SIGNAL` is a **percentage**, not dBm. The `SECURITY` column distinguishes Personal (`WPA2`) from Enterprise (`WPA2 802.1X`).
- The `nmcli` message is a little cryptic: “secrets” here means the password. The system tried the saved password, it did not work, and it does not have another one.
- The log is clearer: the **4-way handshake** failed, and the key is probably wrong (`WRONG_KEY`).

Here is the answer to **P-L52-02**: it is **B**. It is Monday, the password has changed, and the computer is still using Friday's. If the access point were faulty (**A**), the person sitting next to her would have the same problem. If there were no addresses left (**C**), the password would be accepted and the fault would come later: on Linux, you would usually see no IPv4 address at all (on Windows or macOS, a `169.254`). DNS (**D**) comes later still.

**The fix:** make the computer forget the network, then connect again.

```text
$ nmcli connection delete "Ponte-Guest"
$ nmcli --ask dev wifi connect "Ponte-Guest"
Password: ********
Device 'wlp2s0' successfully activated with '…'.
```

> **In the real world · The message changes, the fact is the same.** With a wrong password, Windows usually says that it can't connect to this network, a Mac asks for the password again, and a phone stays on “Authenticating…” and then goes back to “Saved”. Do not memorize the wording: recognize the **point** where the chain stops.

<a id="ct-l52-01"></a>
**Your turn · CT-L52-01** · three variations of the same error

For each case, write the step where the chain stops, the most likely cause, and the first fix.

1. An old laptop sees `Ponte-Guest`. The password has just been copied from the sign, character by character, and it is rejected. Yesterday the consultant tried switching the network to **WPA3 only**.
2. A member cannot get into `Ponte-Members` from either their laptop or their phone. The other members can. This member's contract expired on the 30th.
3. **No** member can get into `Ponte-Members`; `Ponte-Guest` works.

<details>
<summary>Solution</summary>

1. **Authentication**, but not because of the password: it is the **security type**. The network card does not support WPA3 (SAE). Fixes: update the driver, use WPA2/WPA3 transition mode, or use a cable. Do not go back to WPA or WEP.
2. **Authentication**, and the problem **follows the person**, not the device: the **account** was disabled when the contract expired. The network is doing its job: this is a matter to settle with the front office.
3. It affects **all** the Enterprise users, and only them: **RADIUS server** down or unreachable, mismatched shared secret, expired certificate (L51). Changing the users' passwords does not help.

The question that separates the three cases is always the same: does the fault follow **the device**, **the person**, or **the network**?

</details>

<a id="q-l52-04"></a>
**Stop and try · Q-L52-04** · *matching*

Match what you read to the step where the chain stopped.

| Observation | Step |
| --- | --- |
| 1. `reason=WRONG_KEY` in the log | a. Signal |
| 2. `169.254.8.19`, Wi-Fi connected | b. Authentication |
| 3. SNR of 8 dB | c. DNS |
| 4. `ping 203.0.113.53` works, `ping www.rossisgarage.example` says “could not find host” | d. Address |

<details>
<summary>Feedback</summary>

**1–b, 2–d, 3–a, 4–c.**

</details>

---

<a id="l52_6"></a>
## 52.6 Marco and Sofia: connected, but not to everything

<a id="es-l52-02"></a>
**Worked example · ES-L52-02** · Marco's missing printer

Marco is connected and can browse: connection, address, gateway, and DNS all work. One question in the tree is left: **is it the right network?**

```text
C:\> netsh wlan show interfaces

    Name                   : Wi-Fi
    State                  : connected
    SSID                   : Ponte-Guest
    AP BSSID               : 00:00:5e:00:53:a2
    Network type           : Infrastructure
    Radio type             : 802.11ax
    Authentication         : WPA2-Personal
    Cipher                 : CCMP
    Band                   : 5 GHz
    Channel                : 36
    Receive rate (Mbps)    : 573.5
    Transmit rate (Mbps)   : 573.5
    Signal                 : 90%
    Profile                : Ponte-Guest
```

(On a Windows system in another language, the labels are translated, and some lines change with the version.)

1. Excellent signal: 90% (a percentage here too).
2. `SSID: Ponte-Guest`: this is the **guest** network. `ipconfig` confirms it: `10.20.20.83`.
3. The printer is `10.20.10.21`, in VLAN 10. From the guest network, the filter lets only Internet traffic through: the printer cannot be seen, **and that is how it should be**.

This morning, as soon as he arrived, Marco connected to the guest network with the new password from the sign. Windows saved it and, when Marco opened the laptop again at his desk, it reconnected to that network on its own. **The fix:**

```text
C:\> netsh wlan connect name="Ponte-Members"
C:\> netsh wlan delete profile name="Ponte-Guest"
```

The second line makes the laptop **forget** the guest network, so that it does not happen again tomorrow. Now `ipconfig` shows `10.20.10.91`, and the document prints.

**The reasoning in brief:** “the Internet works, internal resources do not” points to the **wrong network** or to a filter. The IP address reveals it in a second.

Here is the answer to **P-L52-01**: it is **C**. The driver (**A**) was fine on Friday. Restarting the AP (**B**) would have disconnected everyone because of one person's problem. DNS (**D**) works, since Marco can browse.

Finally Sofia, the trickiest case. Her Mac is on `Ponte-Members`, with a good signal, and she can browse. Network, address, gateway, and DNS: the tree answers “yes” every time, all the way to the end. That leaves the **service**: the drawings archive is what rejects her. The consultant checks the notes: the archive accepts only certain addresses, and Sofia has a DHCP **reservation**: the MAC address `00:00:5e:00:53:4c` always gets `10.20.10.50`. Over the weekend, Sofia updated macOS and reconnected to the Wi-Fi.

```text
$ networksetup -getinfo "Wi-Fi"
DHCP Configuration
IP address: 10.20.10.143
Subnet mask: 255.255.255.0
Router: 10.20.10.1
…
```

Then the consultant looks at the list of addresses assigned by DHCP: next to `10.20.10.143` is the MAC address `d2:7f:31:08:a4:6e`, not the one in the reservation.

<a id="ct-l52-02"></a>
**Your turn · CT-L52-02** · why does Sofia have a different address?

1. Look at the first byte of the MAC address `d2:…`. What type of address is it?
2. Why did DHCP give her `10.20.10.143` and not `10.20.10.50`?
3. Suggest one fix on the Mac and one, better, on the network.

<details>
<summary>Solution</summary>

1. `d2` = `11010010`. Last bit 0: unicast. Second-to-last bit 1: **locally administered**. It is a **private address** (a randomized one), not the one that belongs to the network card. Reread [11.6 in L11](L11_ethernet_frame_mac.md#l11_6).
2. The reservation recognizes the client by its **MAC address**. The Mac presents itself with a different MAC address, so to DHCP it is a new device, and it receives any free address: right for the network, but not the one on the list. The archive does not recognize `.143` and rejects it: that is why the chain stops only at the last step, at the service.
3. **On the Mac:** in the details of **that network**, you can set the *Private Wi-Fi address* option to *Fixed* (always the same for that network, and the reservation must be updated with it) or to *Off* (the network card's own MAC address). The third choice, *Rotating*, changes it from time to time. These options have been available since macOS Sequoia 15. Leave the private address on for your other networks: it protects your privacy. **On the network:** stop recognizing people by an address. The archive should ask for a **username and password**; an IP address or a MAC address can be copied.

Android phones and iPhones do the same, and Windows has a similar option (*Random hardware addresses*). The names of the options change with the version.

</details>

<a id="q-l52-05"></a>
**Stop and try · Q-L52-05** · *single choice*

A laptop can browse, has `10.20.20.60/24`, and cannot reach the archive `10.20.10.20`. The other members can. What is the first fix?

- **A.** Enter the address `10.20.10.60` by hand.
- **B.** Change the gateway to `10.20.10.1`.
- **C.** Connect it to `Ponte-Members`.
- **D.** Restart the DHCP server.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** The address does not move the laptop to another VLAN: it would lose the Internet too.
- **B.** The gateway must be on the client's network: `10.20.10.1` is not.
- **C.** Correct: the address `10.20.20.x` says that it is on the guest network.
- **D.** DHCP did its job well: it gave out an address from the network the laptop is on.

</details>

---

<a id="l52_7"></a>
## 52.7 Lab and live practice

<a id="a-l52-01"></a>
**Activity · A-L52-01** · four broken clients in Packet Tracer

Build this network and save it as `L52_guasti_client.pkt`. It is a smaller version of the coworking network: a router with VLANs 10 and 20 and DHCP for both, a switch, a server `10.20.10.20` (web and DNS for `archive.pontevecchio.example`), and an access point in VLAN 20 with SSID `Ponte-Guest`, WPA2-Personal, password `Guest-Example-2026`. The guest filter is **not** here: guests can reach the server too. Four clients must open `http://archive.pontevecchio.example`:

| Client | Connection | Must be on |
| --- | --- | --- |
| `PC-A` | cable, Fa0/5 | VLAN 10, DHCP |
| `PC-B` | cable, Fa0/6 | VLAN 10, static address `10.20.10.30` |
| `LAPTOP-C` | Wi-Fi | `Ponte-Guest`, DHCP |
| `LAPTOP-D` | Wi-Fi | `Ponte-Guest`, DHCP |

Check that all four succeed. Then you need the faults, **only one** per client: they are described in the answer below. Have someone else put them in. If you are on your own, put them in yourself, save, and come back to the file after a few days: what matters here is the method, not the surprise. For each client:

1. follow the tree and write down the **last step that succeeded**, before you touch anything;
2. write down the cause you expect;
3. fix it, and check with `ipconfig`, with a ping to the gateway, and with the browser.

For the laptops, look at *Desktop → PC Wireless* (*Link Information* tab and profiles), or *Config → Wireless0*.

<details>
<summary>What to expect</summary>

- **PC-A:** green light, `169.254.x.x`. Last step that succeeded: the connection. `show vlan brief` shows Fa0/5 in VLAN 998. Fix: `switchport access vlan 10`, then DHCP again. This is Elena's case.
- **PC-B:** it opens `http://10.20.10.20`, but not the name. Last step that succeeded: gateway and IP. The DNS address is mistyped (`10.20.10.200`). Fix: `10.20.10.20`.
- **LAPTOP-C:** not associated. The profile has the SSID `Ponte-guest`, with a lowercase g: SSIDs are case-sensitive. Fix: the exact name.
- **LAPTOP-D:** right SSID, not associated. The password in the profile is the old one. Fix: `Guest-Example-2026`.

C and D look alike: in Packet Tracer, the message does not explain the reason. You find it by comparing the profile with the network's settings, item by item: name, security type, password.

</details>

<a id="a-l52-02"></a>
**Activity · A-L52-02** · a variation with no instructions

In the repaired file, invent **two faults** that give the same symptom (`169.254.x.x`) on one Wi-Fi client and on all the clients in VLAN 20. Then write the test that tells them apart without touching the clients.

<details>
<summary>What to expect</summary>

Suitable faults: the access point's port in the wrong VLAN; the DHCP pool for VLAN 20 deleted, or with all its addresses excluded; VLAN 20 removed from the trunk to the router; the `.20` subinterface shut down. All of these affect **all** the guests, so the client has nothing to do with it. The test that tells them apart is done on the network devices: `show vlan brief` for the AP's port, `show interfaces trunk` for the trunk, `show ip interface brief` for the subinterface, `show ip dhcp pool` and `show ip dhcp binding` for the server. A laptop connected by **cable** to a port in VLAN 20 helps: if it receives an address, DHCP works, and the suspect is the AP's port.

</details>

<a id="a-l52-03"></a>
**Activity · A-L52-03** · a health record for your Wi-Fi

On **your own** computer, when the Wi-Fi works well, use the commands in T-L52-04 to note down: SSID, band and channel, signal (say whether it is dBm or a percentage), security, address, gateway, DNS. Then do it again in the part of your home where the Wi-Fi is worst. What changes?

<details>
<summary>Feedback</summary>

The signal, the speed, and sometimes the band or the BSSID change (the client has moved to another channel or another AP). Security, address, gateway, and DNS stay the same: they belong to the network, not to the place. Keep the record: on the day something breaks, you will have the “client that works” to compare with, as the last step of the L23 checklist asks.

</details>

---

<a id="l52_8"></a>
## 52.8 Explain it in your own words

<a id="e-l52-01"></a>
**Explain it in your own words · E-L52-01** · *open answer*

A colleague calls you: “The Wi-Fi isn't working.” Write the three or four questions you ask, in order, and what each answer rules out.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- asks **who** is affected: only the colleague, or others too;
- follows the order connection → address → names;
- asks questions that someone who is not an expert can answer;
- says what each answer rules out.

**Example:** “Is it only you? If the others are working, the access point, DHCP, and the Internet line are fine. Which network are you connected to? Can you read me the name? If it's the guest network, we're already done. If you're not connected, does it ask you for the password, or does the network not show up at all? In the first case it's the password; in the second, you're too far away or your Wi-Fi is off. If you are connected, read me the address: if it starts with 169.254, the network didn't give you one, and it's my job to look at the port or the server.”

</details>

---

<a id="l52_r2"></a>
## Summary

- **Tree:** (cable) link light; (Wi-Fi) I see the SSID → I authenticate → good signal → right network; then, for both, address → gateway → external IP → DNS → service. Find the **last step that succeeded**: if the chain breaks, the fault is right after it; if it is only slow, or only the internal resources are missing, check the signal and the SSID again.
- **Who is affected?** It follows the **wall jack**: port or VLAN. It follows the **computer**: client. It follows the **person**: account. It happens to **everyone**: AP, server, or Internet line.
- **Windows:** `netsh wlan show interfaces`, `show networks mode=bssid`, `show profiles`. It may require location services.
- **macOS:** Option-click the Wi-Fi icon; `sudo wdutil info` (names may appear as `<redacted>`); *Wireless Diagnostics*. `airport` is deprecated: do not count on it.
- **Linux:** `nmcli dev wifi`, `nmcli dev status`, `iw dev … link`, `journalctl`.
- Signal as a **percentage** on Windows and in `nmcli`; in **dBm** on macOS and in `iw`.
- Light on + `169.254` (on Linux, no address) = VLAN or DHCP. Internet works + internal resources do not = wrong network or filter. Password changed = **forget the network** and connect again.
- A **private MAC address** breaks reservations and filters based on the MAC address.

---

<a id="l52_v"></a>
## 52.9 Lesson quiz

Twelve questions; the last four review L23, L49, L51, and L14. Note how sure you are, then check in section 52.10.

<a id="v-l52-01"></a>
### V-L52-01 · single choice

On Windows, you want to see the SSID, channel, signal, and authentication type of the current connection. Which command do you use?

- **A.** `ipconfig /all`
- **B.** `netsh wlan show profiles`
- **C.** `netstat -an`
- **D.** `netsh wlan show interfaces`

<a id="v-l52-02"></a>
### V-L52-02 · scenario

A Linux laptop shows this:

```text
$ iw dev wlp2s0 link
Connected to 00:00:5e:00:53:a1 (on wlp2s0)
	SSID: Ponte-Members
	freq: 5180
	signal: -58 dBm
	tx bitrate: 573.5 MBit/s
$ ip -4 addr show wlp2s0
(no “inet” line)
```

What is the last step that succeeded? Which causes do you rule out, and which remain?

<a id="v-l52-03"></a>
### V-L52-03 · single choice

A recent laptop is right next to the access point but does not see `Lab-6G`; the phone does. The other networks appear on both. What is the most likely cause?

- **A.** The saved password is wrong.
- **B.** The laptop's network card does not support the network's band.
- **C.** DHCP is not answering.
- **D.** The signal is too weak.

<a id="v-l52-04"></a>
### V-L52-04 · matching

Match the system to the tool.

| System | Tool |
| --- | --- |
| 1. Windows | a. `nmcli dev wifi` |
| 2. macOS | b. `netsh wlan show networks mode=bssid` |
| 3. Linux | c. `sudo wdutil info` |

<a id="v-l52-05"></a>
### V-L52-05 · true or false, with reasons

“If the client has received an address from the network's DHCP server, the Wi-Fi password was right.”

<a id="v-l52-06"></a>
### V-L52-06 · multiple choice (more than one correct answer)

A single user cannot authenticate to an Enterprise network from **any** of their devices. The other users can. Which causes are plausible? Select all the correct answers.

- **A.** Their account is disabled.
- **B.** The RADIUS server is down.
- **C.** Their password has expired.
- **D.** The shared secret between the controller and the server is wrong.
- **E.** The laptop's Wi-Fi card is faulty.

<a id="v-l52-07"></a>
### V-L52-07 · find the mistake

A technician writes: “User connected to `Ponte-Guest`, the printer can't be seen. I opened the filter from VLAN 20 to VLAN 10, and now it works. Case closed.” What is wrong with this?

<a id="v-l52-08"></a>
### V-L52-08 · open answer

Why is the question “Is it only you?” worth more than ten commands?

<a id="v-l52-09"></a>
### V-L52-09 · review L23 · scenario

A PC on Wi-Fi has `10.20.10.77`, mask `255.255.255.0`, gateway `10.20.20.1`, DNS `10.20.10.20`, all entered by hand. It can reach the printer `10.20.10.21`, but not the Internet. Find the mistake and the fix.

<a id="v-l52-10"></a>
### V-L52-10 · review L49 · calculation

A client measures RSSI −74 dBm and noise −93 dBm. Calculate the SNR. Is it enough for a video call?

<a id="v-l52-11"></a>
### V-L52-11 · review L51 · single choice

An old handheld terminal supports only WPA2-Personal. Which setting lets it in without taking WPA3 away from recent devices?

- **A.** WPA3-Personal only.
- **B.** WPA2-Enterprise.
- **C.** WPA2/WPA3-Personal transition mode.
- **D.** WPA with TKIP.

<a id="v-l52-12"></a>
### V-L52-12 · review L14 · single choice

Two laptops without DHCP, on the same switch and in the same VLAN, have `169.254.8.19` and `169.254.200.3`. Can they talk to each other?

- **A.** Yes, they are on the same `/16` network.
- **B.** No, they are on two different `/24` networks.
- **C.** No, `169.254` addresses never work.
- **D.** Yes, but only through a gateway.

---

<a id="l52_s"></a>
## 52.10 Explained solutions

<a id="s-v-l52-01"></a>
### Solution V-L52-01

**Correct answer: D.**

- **A.** It shows the IP parameters, not the radio.
- **B.** It lists the **saved** networks, not the current connection.
- **C.** It shows connections and listening ports (L22).
- **D.** Correct.

Reread [52.3](#l52_3).

<a id="s-v-l52-02"></a>
### Solution V-L52-02

Last step that succeeded: the **Wi-Fi connection**, to the right network and with a good signal (−58 dBm, at 5180 MHz, which is channel 36). So you rule out distance, a wrong SSID and, if the connection stays up, the credentials. The client has no IPv4 address: on Linux this is the typical sign that **DHCP did not answer**, while Windows and macOS would show a `169.254`. You ran these commands in the first few seconds: soon NetworkManager will give up and, if the network does not provide an IPv6 address either, it will close the connection too. What remains: the VLAN assigned to the network or to the user, a trunk that does not allow that VLAN, a DHCP server that is down or out of addresses. First question: does it also happen to the others on `Ponte-Members`? Reread [52.2](#l52_2).

<a id="s-v-l52-03"></a>
### Solution V-L52-03

**Correct answer: B.**

- **A.** A wrong password stops you from getting in, not from **seeing** the network.
- **B.** Correct: if the network transmits only at 6 GHz, you need a Wi-Fi 6E or 7 card.
- **C.** DHCP comes after the connection.
- **D.** The laptop is right next to the AP.

Reread [52.2](#l52_2) and [49.5 in L49](L49_wifi_radio.md#l49_5).

<a id="s-v-l52-04"></a>
### Solution V-L52-04

**1–b, 2–c, 3–a.** Reread [52.3](#l52_3).

<a id="s-v-l52-05"></a>
### Solution V-L52-05

**True.** Until authentication is complete, the access point does not let DHCP messages through. An address received from the network proves that authentication succeeded. Beware of two traps: a `169.254` is **not** an address received from the network, and an address entered by hand proves nothing. Reread [52.2](#l52_2).

<a id="s-v-l52-06"></a>
### Solution V-L52-06

**Correct answers: A, C.**

- **A.** Correct: the fault follows the person.
- **B.** Nobody would be able to get in.
- **C.** Correct: this too affects only that user.
- **D.** This too would stop all the Enterprise users.
- **E.** It does not explain why the other devices fail too.

Reread [52.5](#l52_5).

<a id="s-v-l52-07"></a>
### Solution V-L52-07

The technician “fixed” the wrong thing. The filter was doing its job: guests must not see the members' network. Now **all** the guests can reach the printer and the archive, all because one user was simply on the **wrong network**. The right fix is to connect that user to `Ponte-Members` and make the computer forget `Ponte-Guest`; and the filter must be restored immediately. Reread [52.6](#l52_6).

<a id="s-v-l52-08"></a>
### Solution V-L52-08

Because it splits the problem in two. If it happens to **one** person, the access point, DHCP, DNS, and the Internet line are working: you look at that person's client, port, or account. If it happens to **everyone**, there is no point in touching the clients: the fault is in something they have in common. A two-second answer rules out half of the causes. Reread [52.4](#l52_4) and [52.5](#l52_5).

<a id="s-v-l52-09"></a>
### Solution V-L52-09

The **gateway** `10.20.20.1` is not on the PC's network (`10.20.10.0/24`): it is the guest network's gateway. The printer is local, so it works without a gateway; the Internet does not. Fix: go back to **DHCP**, or enter `10.20.10.1`. Reread [23.6 in L23](L23_client.md#l23_6).

<a id="s-v-l52-10"></a>
### Solution V-L52-10

SNR = −74 − (−93) = **19 dB**. It may be enough for browsing, but for a **video call** the reference values are 25 dB of SNR and −67 dBm of signal: here both are below that, so expect choppy video. Reread [49.4 in L49](L49_wifi_radio.md#l49_4).

<a id="s-v-l52-11"></a>
### Solution V-L52-11

**Correct answer: C.**

- **A.** The old terminal would be left out.
- **B.** Enterprise requires 802.1X, which the terminal does not support.
- **C.** Correct: the same SSID accepts both. Alternatively, use a separate network for the old devices.
- **D.** It is obsolete: it would lower security for no reason, since the terminal supports WPA2.

Reread [51.6 in L51](L51_sicurezza_wifi.md#l51_6).

<a id="s-v-l52-12"></a>
### Solution V-L52-12

**Correct answer: A.**

- **A.** Correct: the link-local block is `169.254.0.0/16`, so the two are neighbors.
- **B.** The mask is `/16`, not `/24`.
- **C.** They do work, but only between neighbors on the same local network.
- **D.** Neighbors do not need a gateway, and in any case routers do not forward these addresses.

Reread [14.4 in L14](L14_indirizzi_speciali.md#l14_4).

---

<a id="l52_k"></a>
## 52.11 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L52-01 | The four Wi-Fi steps before the address? | I see the SSID, I authenticate, the signal is good, it is the right network |
| K-L52-02 | Wi-Fi status on Windows? | `netsh wlan show interfaces` |
| K-L52-03 | Wi-Fi status on macOS? | Option-click the icon; `sudo wdutil info` |
| K-L52-04 | Visible networks on Linux? | `nmcli dev wifi` (signal as a percentage) |
| K-L52-05 | Light on and `169.254` on just one wall jack? | Port in the wrong VLAN |
| K-L52-06 | Internet works, internal printer doesn't? | Wrong network (guest) or filter: check the SSID and the IP address |
| K-L52-07 | The network password has changed: what do you do on the client? | Forget the saved network and connect again |
| K-L52-08 | No Enterprise user can get in, but Personal works? | RADIUS server, shared secret, or certificate |
| K-L52-09 | Why does a DHCP reservation stop working after an update? | The client is using a private MAC address different from the registered one |
| K-L52-10 | What is the first question to ask? | “Is it only you?” |

---

<a id="l52_f"></a>
## Lesson sources

- Microsoft, documentation for `netsh wlan` and notes on location permissions for Wi-Fi information in Windows 11. The message about location permission was read on an Italian Windows 11 system on December 20, 2026.
- Apple, *Use Wireless Diagnostics on your Mac* and *Use private Wi-Fi addresses on Apple devices*; manual page for `wdutil` (unofficial copy) (the Apple guide describes macOS 27). The *Private Wi-Fi address* options come from Apple support page 102509 (consulted on December 20, 2026). For now, the deprecation of `airport` and the text `<redacted>` are based on discussions among users and developers: to be confirmed on a Mac → source not yet confirmed.
- Manual pages for `nmcli` and `nm-settings-nmcli` (NetworkManager), `iw`, and `wpa_supplicant`.
- NetworkManager, *NMSettingIP4Config* (`link-local` property: unless set otherwise, the `169.254` address is enabled only with the `link-local` method, not with DHCP), https://networkmanager.dev/docs/libnm/latest/NMSettingIP4Config.html.
- Apple, Mac User Guide, pages on setting up or removing Wi-Fi network settings and on Wi-Fi settings on Mac: *Advanced*, *Other Networks*, *Forget This Network*, https://support.apple.com/guide/mac-help/mchl6129bcb2/mac and https://support.apple.com/guide/mac-help/mh11935/mac.
- Microsoft Learn, *Configure EAP profiles and settings*: the path *Manage known networks → Add network*, https://learn.microsoft.com/en-us/windows-server/networking/technologies/extensible-authentication-protocol/configure-eap-profiles.
- Cisco, *Consolidated Command Reference, Catalyst 2960-X, IOS 15.2(7)E*, “Interface and Hardware Commands”: `show interfaces switchport`.
- D. Eastlake, J. Abley, Y. Li, *IANA Considerations and IETF Protocol and Documentation Usage for IEEE 802 Parameters*, RFC 9542, 2024 (documentation MAC addresses `00-00-5E-00-53-xx`); it replaces RFC 7042 from 2013.
- Cisco, official exam topics for 200-301 v2.0: objective 1.6.

Ponte Vecchio Coworking and the five people are fictional. The outputs are reconstructed and shortened, and should be compared with real systems: labels and columns change with the version and the language. The MAC addresses `00:00:5e:00:53:xx` are reserved for documentation; `d2:7f:31:08:a4:6e` is an example of a locally administered address. The passwords are lab examples.

---

[← Lesson 51 · Wi-Fi security](L51_sicurezza_wifi.md) · [Contents](../README.md#contents) · [Lesson 53 · Thinking about security →](L53_sicurezza_concetti.md)
