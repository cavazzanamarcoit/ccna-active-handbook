<a id="l44"></a>
# Lesson 44 · DNS

*Part VI · Services that make everything work*

| | |
| --- | --- |
| **Time** | About an hour and three quarters, including the lab. The natural break is after section 44.5. |
| **You need** | A notebook, the terminal on your computer (with Internet access), and Packet Tracer. |
| **Before this lesson** | [L22 TCP and UDP](L22_tcp_udp.md) (ports) and [L23 The client: configuring and checking](L23_client.md) (where to read the DNS server). [L43 DHCPv4](L43_dhcpv4.md) also helps (the DNS option in the pools). |
| **CCNA v2.0 exam** | 4.4: troubleshoot problems with DNS records (A, AAAA, CNAME, MX, NS, and PTR) for access by name to hosts, web applications, and mail servers. The objective does not mention resolution, caching, or IOS commands, but you cannot troubleshoot without them. |

**By the end of this lesson, you will be able to:**

1. explain how the space of **domain names** is organized and who is **authoritative** for a name;
2. describe a complete **resolution**: the client's **recursive** query and the resolver's **iterative** queries;
3. explain the **cache** and the **TTL**, and predict when a change becomes visible;
4. recognize **A, AAAA, CNAME, MX, NS, and PTR** records (plus SOA and TXT) and query them with `nslookup`, `Resolve-DnsName`, and `dig`;
5. configure DNS on a Cisco router: `ip domain-lookup`, `ip name-server`, `ip host`, and `ip dns server`.

---

<a id="l44_1"></a>
## 44.1 Today's problem: the website and the mail

Marta has been thinking big. She has registered the domain **`rossisgarage.example`** with the provider, which also handles its mail. An agency has built her a website, `www.rossisgarage.example`, hosted by an outside company. On Wednesday morning she leaves a sheet of paper on your desk with three lines on it:

> 1. “The new website: I can see it from home, but at the garage I still see the temporary ‘under construction’ page. Why?”
> 2. “Customers say that emails to `info@rossisgarage.example` bounce back. The provider says the mailbox exists.”
> 3. “Can we type `shopapp.rossisgarage.example` instead of `192.168.10.170`? Nobody can remember the numbers.”

Three different problems, one protocol: **DNS** (*Domain Name System*), the service that translates names into addresses. You have come across it many times as “the thing that, when it breaks, makes names stop working” (L21, L23). Today you look inside.

<a id="l44_p"></a>
### Take a guess

<a id="p-l44-01"></a>
**Take a guess · P-L44-01** · *prediction*

Marta's PC asks its DNS server for the address of `www.rossisgarage.example`, a name the server has never heard of. To find the answer, someone has to query several servers scattered around the Internet. Who does this round of queries?

- **A.** Marta's PC, which queries one server after another.
- **B.** A central Internet server, which knows every name in the world.
- **C.** The DNS server the PC asked, or one that it forwards to.
- **D.** The website's server, which answers anyone looking for it.

<a id="p-l44-02"></a>
**Take a guess · P-L44-02** · *prediction*

Marta's website works and the `info@` mailbox exists, but the emails customers send bounce back. What is most likely missing from the DNS of `rossisgarage.example`?

- **A.** The record that says which server receives the domain's mail.
- **B.** The website's IPv6 record.
- **C.** The reverse record, from the address to the name.
- **D.** Nothing: DNS has nothing to do with mail.

The answers will come in sections 44.3 and 44.5.

<a id="l44_r"></a>
### What you need to know already

<a id="r-l44-01"></a>
**Quick check · R-L44-01**

Which port does DNS use, and which transport protocol does it usually run on?

<details>
<summary>Feedback</summary>

Port **53**, usually over **UDP** (short queries and responses); over TCP for large responses. Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

</details>

<a id="r-l44-02"></a>
**Quick check · R-L44-02**

`ping 1.1.1.1` gets replies, but `ping www.supplier.example` gives “Ping request could not find host”. Where is the problem?

<details>
<summary>Feedback</summary>

In **DNS**: the network works (the address replies), but the translation of the name fails. Reread [21.3 in L21](L21_icmp_ping_traceroute.md#l21_3) and the troubleshooting ladder in [23.6 in L23](L23_client.md#l23_6).

</details>

<a id="r-l44-03"></a>
**Quick check · R-L44-03**

On a Windows PC, which command shows you the DNS server it is using? And on Linux?

<details>
<summary>Feedback</summary>

`ipconfig /all` (the “DNS Servers” line) on Windows; `resolvectl status` on Linux. Reread [23.3](L23_client.md#l23_3) and [23.4 in L23](L23_client.md#l23_4).

</details>

---

<a id="l44_2"></a>
## 44.2 A tree of names

You read a name such as `www.rossisgarage.example` **from right to left**, from the general to the specific, like reading a postal address from the bottom up (first the country, then the city, then the street):

- at the very top is the **root**, written as a final dot that is usually left out: `www.rossisgarage.example.`;
- below the root are the **top-level domains** (*TLDs*): `.it`, `.com`, `.org`… and, in books, `.example`;
- below the TLD is the **domain** that someone has registered: `rossisgarage.example`;
- below the domain are the names the owner creates as they like: `www`, `booking`, `mail`…

The complete name, from the leaf all the way to the root, is called the **FQDN** (*Fully Qualified Domain Name*).

No server knows every name. The tree is divided into **zones**, and each zone has its own **authoritative** servers: the ones that hold the official list of its names. The root servers only know who manages each TLD. The servers for the `.example` TLD only know who manages each domain below it, such as `rossisgarage.example`. The authoritative servers for `rossisgarage.example`, which belong to Marta's provider (`ns1.provider.example` and `ns2.provider.example`), know `www`, `booking`, and the other names in the zone. It is a chain of **delegations**.

> **In the real world · `.example`.** The `.example` domain is reserved for examples and **does not exist** on the Internet, just like the addresses `203.0.113.0/24`. In the story, pretend that it exists. In your home lab, use real names only for looking things up, never for configuring.

<a id="f-l44-01"></a>
**Figure 44.1**

![Tree of domain names: the root at the top; below it, top-level domains such as it, com, and example; below example, the domains rossisgarage and provider; below rossisgarage, the names www and booking; below provider, the names ns1, ns2, and mail. Four boxes mark the zones: root, example, rossisgarage.example, and provider.example. Each zone is managed by its own authoritative servers.](../figure/L44/F-L44-01.svg)

The name space is a tree: the root delegates the TLDs, the TLDs delegate the domains, and each zone has its own authoritative servers.

<a id="q-l44-01"></a>
**Stop and try · Q-L44-01** · *single choice*

In the name `mail.provider.example`, which part is the top-level domain?

- **A.** `mail`
- **B.** `provider`
- **C.** `example`
- **D.** The root.

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** `mail` is the leftmost name, the “leaf”: the most specific level.
- **B.** `provider` is the second level, the registered domain.
- **C.** Correct: the TLD is the last label written on the right (before the root's dot, which is usually left out).
- **D.** The root is above the TLD. Its label is empty: in a name written out in full, the only sign of it is the final dot.

</details>

---

<a id="l44_3"></a>
## 44.3 Resolution: recursive and iterative

Two kinds of players take part in resolving a name.

- The **client's resolver** (*stub resolver*): the small part of the operating system that asks questions on behalf of programs. It cannot walk through the tree; all it can do is ask a server and wait.
- The **recursive server** (*recursive resolver*): the DNS server configured on the client (the one you read in `ipconfig /all`). It takes charge of the query and finds the answer, asking other servers if necessary.

There are also two ways of asking:

- a **recursive** query: “give me **the answer**, whatever work it takes”. This is what the client sends to its server;
- an **iterative** query: “tell me what you know”. The server replies with the answer if it is authoritative, or else with a **referral**: “I don't know, but ask these servers”. This is how the recursive server queries the root, the TLD, and the authoritative servers.

<a id="es-l44-01"></a>
**Worked example · ES-L44-01** · looking up `www.rossisgarage.example`

Marta's PC asks `R1-GARAGE` for the name (after this lesson, it will be the garage's DNS server). R1 does not do the round of queries itself: it is a simple **forwarder**, and it passes the query to the provider's DNS server, `203.0.113.53`, which is a recursive server. None of them has the name in memory.

1. **PC → R1** (recursive): “address of `www.rossisgarage.example`?”.
2. **R1 → `203.0.113.53`** (recursive): the same query, forwarded.
3. **`203.0.113.53` → a root server** (iterative). Response: “I don't know; for `.example`, ask these TLD servers”.
4. **`203.0.113.53` → a server for the `.example` TLD** (iterative). Response: “I don't know; `rossisgarage.example` is delegated to `ns1.provider.example` and `ns2.provider.example`”.
5. **`203.0.113.53` → `ns1.provider.example`** (iterative). **Authoritative** response: “`www.rossisgarage.example` is `203.0.113.200`, valid for 3600 seconds”.
6. The provider's server answers R1, and R1 answers the PC. Both of them **remember** the answer (44.4).

**The reasoning in brief:** the client sends one recursive query and waits; the recursive server does the round of iterative queries, from the root to the authoritative server.

Here is the answer to **P-L44-01**: it is **C**. The **recursive server** does the round of queries: here, that is the provider's server, to which R1 forwards the query. The PC (**A**) sends just one query. No server knows every name (**B**): the root only knows the TLDs. And the website's server (**D**) takes no part: DNS knows where the website is, but the website knows nothing about DNS.

<a id="f-l44-02"></a>
**Figure 44.2**

![The PC sends a recursive query to R1, which forwards it to the provider's server. The provider's server sends iterative queries: to the root, which refers it to the .example servers, which refer it to the domain's authoritative servers. The authoritative server replies with the address and the TTL. The answer goes back to the PC and is stored in the caches.](../figure/L44/F-L44-02.svg)

Resolution: one recursive query from the PC to its server, then iterative queries from the root to the authoritative server, and the answer that comes back and stays in the caches.

**UDP or TCP?** Normal queries and responses are small and travel over **UDP, port 53**: there is no connection to open, just one query and one response. If a query gets no response, the resolver repeats it or tries another server. DNS uses **TCP, port 53**, instead when the response is too large for a single UDP message (the server sends it truncated, with a flag set, and the client asks again over TCP) and for **zone transfers**, in which a secondary authoritative server copies the whole zone from the primary. There are also encrypted versions of DNS (over TLS, port 853, or inside HTTPS, port 443): they hide the queries from anyone listening along the way.

<a id="q-l44-02"></a>
**Stop and try · Q-L44-02** · *single choice*

A root server receives the query “address of `www.rossisgarage.example`?” from the provider's server. What does it reply?

- **A.** The address `203.0.113.200`.
- **B.** A referral: the list of authoritative servers for the `.example` TLD.
- **C.** An error: the name does not exist.
- **D.** A referral to the servers for `rossisgarage.example`.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** The root does not know the addresses of individual names: it delegates.
- **B.** Correct: the root only knows who manages each TLD.
- **C.** The name exists: the root is simply not the place to find out about it.
- **D.** The TLD server knows this, not the root: each level only knows the level below it.

</details>

---

<a id="l44_4"></a>
## 44.4 The cache and the TTL

Starting again from the root for every query would be slow, and the root would be swamped. That is why whoever receives an answer **keeps** it for a while: this is the DNS **cache**. It is the same idea as the ARP table in L20: look in memory before asking, and let old entries expire. There is one important difference. In the ARP table, the device decides how long to keep an entry; in DNS, **the owner of the name** decides.

Every record has a **TTL** (*Time To Live*) in **seconds**, which the owner writes in the zone. Whoever receives the answer can keep it in the cache for that long at most, and then has to ask again. (It has the same name as the TTL of IP packets in L21, but it is something completely different: that one counted routers, this one counts seconds.)

These all have a cache:

- the provider's **recursive server**, the most important one: it serves thousands of customers;
- **R1**, when it acts as the garage's DNS server;
- the PC's **operating system**: on Windows you view the cache with `ipconfig /displaydns` and clear it with `ipconfig /flushdns`; on Linux with systemd you clear it with `resolvectl flush-caches`;
- often the **browser** too.

**Negative** answers (“this name does not exist”) also stay in the cache, for a time set by the zone. If you look up a name before it has been created, the “does not exist” answer can linger for a while even afterwards.

Now you can answer the **first line on Marta's sheet**. The agency had put the temporary page online on a temporary server, `203.0.113.150`, with a `www` record whose TTL was **86400** seconds (24 hours). Yesterday at 17:00 it moved the site to the final server, `203.0.113.200`, and changed the record. But yesterday morning the PCs at the garage had already looked up the site: the DNS server they use has `www → 203.0.113.150` in its cache, and this morning the entry has not expired yet. At home, Marta uses a different DNS server, which did not have the name in its cache: it asked the authoritative servers and got the new address right away.

What can you do? Wait: the entry expires within 24 hours of yesterday morning's query, and everything sorts itself out. Clearing the PC's cache does little good if the old answer is in the cache of a server that is not yours. The real lesson is for next time: **before** you change an address, lower the TTL (for example to 300 seconds) a day ahead; make the change; then raise it again.

<a id="q-l44-03"></a>
**Stop and try · Q-L44-03** · *multiple choice (more than one correct answer)*

Which statements about the DNS cache are true? Select all the correct answers.

- **A.** The owner of the zone decides the TTL of a record.
- **B.** The TTL of a DNS record is measured in the number of routers crossed.
- **C.** The client's operating system keeps a DNS cache too.
- **D.** Clearing your own PC's cache also clears the one on the provider's server.
- **E.** The answer “the name does not exist” can stay in the cache.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, E.**

- **A.** Correct: it is written in the zone, next to the record.
- **B.** That is the TTL of IP packets (L21). The DNS TTL is in **seconds**.
- **C.** Correct.
- **D.** Each cache is independent: `ipconfig /flushdns` clears only the one on your PC.
- **E.** Correct: this is negative caching.

</details>

---

<a id="l44_5"></a>
## 44.5 Record types

A zone is a list of **records** (*resource records*). Every record has a name, a TTL, a **type**, and a value.

<a id="t-l44-01"></a>
**Table 44.1 · T-L44-01** · the record types to know

| Type | What it says | Example |
| --- | --- | --- |
| **A** | name → **IPv4** address | `www.rossisgarage.example` → `203.0.113.200` |
| **AAAA** | name → **IPv6** address | `www.rossisgarage.example` → `2001:db8:c0de::200` |
| **CNAME** | name → **another name** (alias; the target is the *canonical name*) | `booking.rossisgarage.example` → `rossi.calendar.example` |
| **MX** | domain → receiving **mail server**, with a **preference** | `rossisgarage.example` → `10 mail.provider.example` |
| **NS** | zone → its **authoritative servers** | `rossisgarage.example` → `ns1.provider.example`, `ns2.provider.example` |
| **PTR** | address → name (**reverse** resolution) | `200.113.0.203.in-addr.arpa` → `www.rossisgarage.example` |
| **SOA** | the zone's own data: primary server, contact, serial number, timers | one per zone |
| **TXT** | free text, used for verification and mail rules | `"v=spf1 include:_spf.provider.example -all"` |

Some details that matter:

- **CNAME.** A name with a CNAME cannot have any other records: it only points to another name. The resolver follows the chain (`booking` → `rossi.calendar.example` → its A record). Marta uses one for the page where customers book their car service, which is on an outside platform: if the platform changes its address, Marta does not have to change anything.
- **MX.** The number is a **preference**: the server with the **lowest** value is tried first; the others are backups. An MX record points to a **name** (which will have its own A or AAAA record), never directly to an address.
- **PTR.** For reverse resolution you write the octets of the address in **reverse order**, followed by `in-addr.arpa` (for IPv6, `ip6.arpa`, one hexadecimal digit at a time). `192.168.10.170` becomes `170.10.168.192.in-addr.arpa`. The PTR records of a public address are usually managed by whoever owns the address, meaning the provider or the hosting company.
- **TXT.** The best-known use is **SPF**, which says which servers may **send** mail on behalf of the domain; the recipients' servers check it to spot forgeries.

After today's fixes, Marta's zone reads like this (this is the standard zone file format; TTLs are in seconds):

```
rossisgarage.example.           3600  IN  SOA   ns1.provider.example. hostmaster.provider.example. (
                                               2027051901 7200 900 1209600 3600 )
rossisgarage.example.           3600  IN  NS    ns1.provider.example.
rossisgarage.example.           3600  IN  NS    ns2.provider.example.
rossisgarage.example.           3600  IN  A     203.0.113.200
rossisgarage.example.           3600  IN  MX    10 mail.provider.example.
rossisgarage.example.           3600  IN  TXT   "v=spf1 include:_spf.provider.example -all"
www.rossisgarage.example.       3600  IN  A     203.0.113.200
www.rossisgarage.example.       3600  IN  AAAA  2001:db8:c0de::200
booking.rossisgarage.example.   3600  IN  CNAME rossi.calendar.example.
```

Now for the **second line on the sheet**. Until today, the zone had no **MX** line. A mail server that has to deliver a message to `info@rossisgarage.example` asks DNS: “MX for `rossisgarage.example`?”. If there is no MX, the mail rules say to try the address of the domain itself (its A record): `203.0.113.200`, the **website's** server, which does not receive mail. The message finds nobody to accept it and, after a few attempts, bounces back. The provider adds `MX 10 mail.provider.example`, and mail starts to arrive.

Here is the answer to **P-L44-02**: it is **A**, the **MX** record. The IPv6 record (**B**) concerns the website, which works. The reverse record (**C**) matters for those who **send** mail (many servers reject senders without a consistent PTR), not for those who receive it. And DNS has everything to do with it (**D**): DNS is what says where to deliver a domain's mail.

<a id="q-l44-04"></a>
**Stop and try · Q-L44-04** · *single choice*

A domain has two MX records: `20 mx2.mail.example` and `10 mx1.mail.example`. Which one does a server with a message to deliver try first?

- **A.** `mx2.mail.example`, because it has the highest number.
- **B.** The one listed first in the zone.
- **C.** Either one at random: the numbers are only there to share the load.
- **D.** `mx1.mail.example`, because it has the lowest preference value.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** With MX, the **lowest** value wins, the opposite of HSRP priority (L42).
- **B.** The order in the zone does not matter.
- **C.** Random choice applies only between records with the **same** preference.
- **D.** Correct: `mx2` is the backup.

</details>

> **Break.** If you need to, stop here. When you come back, recite the six main record types with an example of each, and explain in one sentence why Marta's mail was bouncing.

---

<a id="l44_6"></a>
## 44.6 Querying DNS: nslookup, Resolve-DnsName, dig

Three tools let you see what DNS returns without going through the browser.

**`nslookup`** exists on Windows, macOS, and Linux. From Marta's PC, after today's changes:

```
C:\> nslookup www.rossisgarage.example
Server:  UnKnown
Address:  192.168.10.189

Non-authoritative answer:
Name:    www.rossisgarage.example
Addresses:  2001:db8:c0de::200
          203.0.113.200
```

- **Server / Address:** the DNS server that was queried, which is the one configured on the PC (R1). “UnKnown” is not an error: `nslookup` also looks up the server's **name** with a reverse query, and there is no PTR for `192.168.10.189`;
- **Non-authoritative answer:** R1 is not authoritative for `rossisgarage.example`: the answer comes from a cache or from forwarding;
- then come the name and the addresses, IPv6 and IPv4.

`nslookup` also accepts the record type and the server to query: `nslookup -type=MX rossisgarage.example` asks for the MX records; `nslookup www.rossisgarage.example 203.0.113.53` queries the provider's server directly, bypassing the configured one. It is the quickest way to find out whether the problem is **your** DNS server or the name itself.

**`Resolve-DnsName`**, in PowerShell, gives tidier output and shows the TTL:

```
PS C:\> Resolve-DnsName booking.rossisgarage.example

Name                           Type   TTL   Section    NameHost
----                           ----   ---   -------    --------
booking.rossisgarage.example   CNAME  3600  Answer     rossi.calendar.example

Name       : rossi.calendar.example
QueryType  : A
TTL        : 3600
Section    : Answer
IP4Address : 203.0.113.77
```

Here you see the CNAME chain: the name is an alias for `rossi.calendar.example`, which has the address `203.0.113.77`. With `-Type MX` you ask for the MX records:

```
PS C:\> Resolve-DnsName rossisgarage.example -Type MX

Name                      Type   TTL   Section    NameExchange              Preference
----                      ----   ---   -------    ------------              ----------
rossisgarage.example      MX     3600  Answer     mail.provider.example     10
```

**`dig`**, on Linux and macOS (on Linux you sometimes have to install it), is the system administrator's tool. Here is what it showed on the diagnostic station at **8:30 this morning**, before the changes, when the website still looked old:

```
$ dig www.rossisgarage.example

; <<>> DiG 9.18.28 <<>> www.rossisgarage.example
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41872
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;www.rossisgarage.example.      IN      A

;; ANSWER SECTION:
www.rossisgarage.example. 5400  IN      A       203.0.113.150

;; Query time: 2 msec
;; SERVER: 192.168.10.246#53(192.168.10.246) (UDP)
;; MSG SIZE  rcvd: 69
```

- **status: NOERROR:** the name exists (if it did not, you would see `NXDOMAIN`);
- **flags:** `qr` means this is a response, `rd` that the client asked for recursion, `ra` that the server offers it. **`aa`** (*authoritative answer*) is missing: the response does not come from an authoritative server;
- **ANSWER SECTION:** the record, with the **remaining TTL**: 5400 seconds. The record entered the cache with 86400, so 86400 − 5400 = 81000 seconds have passed, or 22 and a half hours. The query was therefore made at 10:00 yesterday, before the change at 17:00. Here is the proof that it comes from a cache: an old address and a TTL that is counting down. You also know when it will all sort itself out: in an hour and a half, at 10:00;
- **Query time: 2 msec:** a response from the cache, very fast;
- **SERVER:** who answered, the provider's box, over **UDP** port 53.

<a id="cg-l44-01"></a>
**Guided case · CG-L44-01** · reading `dig` at Marta's home

This morning, before coming to the garage, you stopped by Marta's home and ran the same command from your laptop, connected to her network. Here are the important lines:

```
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
www.rossisgarage.example. 3600  IN      A       203.0.113.200
;; Query time: 148 msec
;; SERVER: 192.168.1.1#53(192.168.1.1) (UDP)
```

Fill in the blanks.

1. From Marta's home you see the address **____**, that is, the **____** website (new or old).
2. The TTL is **____**: the record has just arrived from the authoritative server, because it is at its full value, and the zone now uses a TTL of **____** (one hour).
3. The response time, **____** ms, is much longer than the one at the garage: the home server **____** (had / did not have) the name in its cache, so a full round of queries was needed.
4. The response **____** (is / is not) authoritative, because **____** is missing from the flags.

<details>
<summary>Feedback</summary>

1. **`203.0.113.200`**, the **new** website.
2. TTL **3600**, which is the full value: no time has passed in a cache yet. The zone now uses **3600** seconds.
3. **148** ms; the home server **did not have** the name in its cache.
4. It **is not** authoritative: **`aa`** is missing. The home server (the modem-router `192.168.1.1`) is a go-between, not the owner of the zone.

</details>

---

<a id="l44_7"></a>
## 44.7 DNS on Cisco devices

A Cisco router can use DNS in two ways: as a **client**, to resolve the names you type in the CLI (for example `ping www.rossisgarage.example`), and as a **server**, to answer the PCs.

**The router as a client.**

```
R1-GARAGE(config)# ip domain-lookup
R1-GARAGE(config)# ip name-server 203.0.113.53
R1-GARAGE(config)# ip domain-name rossisgarage.example
```

- `ip domain-lookup`: turns name resolution on. It is **enabled by default**. In recent documentation you will find it written `ip domain lookup`, without the hyphen: it is the new form of the same command, and IOS still accepts the old one;
- `ip name-server`: the DNS server to query (you can list more than one);
- `ip domain-name`: the domain to add to short names. You already needed it in L25 to generate the SSH keys.

If `ip domain-lookup` is on but there is **no** `ip name-server`, the router looks up names by sending a **broadcast** to `255.255.255.255`. This causes an annoyance familiar to anyone who has used IOS: you mistype a command, IOS takes it for the name of a host to connect to, and tries to resolve it.

```
R1-GARAGE# shwo
Translating "shwo"...domain server (255.255.255.255)
% Unknown command or computer name, or unable to find computer address
```

You then wait several seconds before you get the prompt back. In a lab, the usual fix is `no ip domain-lookup`. On a router that has to resolve names, such as R1, name resolution has to stay on. What you can do is tell the lines not to treat unknown words as host names, with `transport preferred none` under `line console 0` and `line vty 0 4`.

**Names entered by hand.** A router also has a small table of local names, which it can use without asking anyone:

```
R1-GARAGE(config)# ip host shopapp.rossisgarage.example 192.168.10.170
```

To see which names the router knows, both those entered by hand and those in the cache:

```
R1-GARAGE# show hosts
Default domain is rossisgarage.example
Name/address lookup uses domain service
Name servers are 203.0.113.53

Codes: UN - unknown, EX - expired, OK - OK, ?? - revalidate
       temp - temporary, perm - permanent
       NA - Not Applicable None - Not defined

Host                                Port  Flags      Age Type   Address(es)
shopapp.rossisgarage.example        None  (perm, OK)  0   IP    192.168.10.170
www.rossisgarage.example            None  (temp, OK)  0   IP    203.0.113.200
…
```

`perm` is a name entered with `ip host`; `temp` is a DNS answer kept in the cache. `clear host NAME` removes a single name from the cache, for example `clear host www.rossisgarage.example`. `clear host *` clears the whole cache: the Cisco documentation does not say that entries made with `ip host` are spared, so on a router that acts as a DNS server it is safer to specify the name.

**The router as a server.** A single line turns R1 into a DNS server for the PCs:

```
R1-GARAGE(config)# ip dns server
```

From then on, R1 answers the DNS queries it receives on its addresses. For the names in its table (`ip host`), it answers by itself; for all the others, it **forwards** the query to the `ip name-server` servers and keeps the answer in its cache. For forwarding to work, name resolution must stay on (`ip domain-lookup`).

<a id="es-l44-02"></a>
**Worked example · ES-L44-02** · R1 becomes the garage's DNS server

This is the **third line on Marta's sheet**, and there is another good reason to do it: the provider has written that in a few weeks its box will switch to bridge mode (L45) and stop answering DNS queries. It is better to move the service now.

1. **R1 resolves names and knows the shop server.**

```
R1-GARAGE(config)# ip domain-lookup
R1-GARAGE(config)# ip domain-name rossisgarage.example
R1-GARAGE(config)# ip name-server 203.0.113.53
R1-GARAGE(config)# ip host shopapp.rossisgarage.example 192.168.10.170
R1-GARAGE(config)# ip dns server
```

2. **The clients have to use it.** In the DHCP pools from L43, the DNS server was the provider's box. You replace it with R1's **real** address in each pool's VLAN: `192.168.10.189` for the office, `.205` for the storeroom, `.221` for the workshop floor, `.125` for the guests, and `192.168.11.61` for voice. In the pool on `R-BODYSHOP` (L43) you enter R1's address on the link between the sites, `192.168.10.241`.

```
R1-GARAGE(config)# ip dhcp pool OFFICE
R1-GARAGE(dhcp-config)# dns-server 192.168.10.189
```

   A new `dns-server` replaces the previous one. The PCs receive the new DNS server at their next lease renewal; if you do not want to wait, use `ipconfig /renew`. A device with a **static** configuration, however, never receives it: on the diagnostic station you have to change the DNS server by hand from `192.168.10.246` (L37) to `192.168.10.221`, and in the same way on Luca's PC, to `192.168.10.241`.

3. **The test.** From Marta's PC, `nslookup shopapp.rossisgarage.example` answers `192.168.10.170`. `ping shopapp` (the short name) works too, because the PC adds the suffix `rossisgarage.example` that it received from DHCP (L43).

Why R1's real address and not the HSRP VIP? The DNS service is configured only on R1, and the VIP is designed for forwarding traffic, not for offering the router's own services: there is no guarantee that DNS will work through it. The consequence is the same as for DHCP (L43): if R1 stops, DNS stops too. For websites this changes little, because with R1 off the Internet is down anyway (L42). For the **shop software**, though, it matters: it can still be reached through R2, but only by typing `192.168.10.170`; the name is no longer translated. That is why, for now, the program on the PCs and tablets stays configured with the address, and the name is a convenience for people. The complete remedy would be to make R2 a DNS server too, with the same `ip host` line, and to put two addresses in the pools, for example `dns-server 192.168.10.189 192.168.10.190`. For now it is a proposal to make to Marta: you will put it into practice in [70.11](L70_bgp.md#l70_11), when R2 has its own line too.

**The reasoning in brief:** the router answers by itself for internal names and forwards the rest to the provider; the clients learn from DHCP to use it as their DNS server. If R1 stops, names stop working too.

> **Common mistake.** Configuring `ip host` and `ip dns server` on R1 and forgetting the **clients**. If the pools still hand out a different DNS server (the provider's box, or the provider's server), the PCs will never ask R1 anything, and the internal name will not work, while Internet websites will. The symptom “the Internet works, the internal name doesn't” points right here.

> **Under the hood · what about Packet Tracer?** Packet Tracer accepts `ip domain-lookup`, `ip name-server`, `ip domain-name`, and `ip host` on routers, but it **does not have** `ip dns server`: a simulated router can send DNS queries but cannot answer them. In the lab, a **Server-PT** with the DNS service will be the garage's DNS server.

---

<a id="l44_8"></a>
## 44.8 Lab: real names and the garage's names

<a id="a-l44-01"></a>
**Activity · A-L44-01** · DNS from your computer

These commands only **read** information. Use real Internet names.

1. Windows: `nslookup example.com`. Which DNS server are you using? Is the answer authoritative?
2. PowerShell: `Resolve-DnsName example.com -Type NS` and then `Resolve-DnsName example.com -Type AAAA`.
3. Run `Resolve-DnsName www.wikipedia.org` twice, a few seconds apart, and look at the TTL. What do you notice? (On Linux or macOS: `dig www.wikipedia.org` twice.)
4. Linux or macOS: `dig -x 1.1.1.1`. What type of record are you asking for, and for which name?

<details>
<summary>What to expect</summary>

1. The server is the one you see in `ipconfig /all`, often your home modem-router. The answer is “non-authoritative”: your server is not the owner of `example.com`.
2. Two or more NS servers (the authoritative servers for `example.com`); an IPv6 address (if the domain publishes one: `example.com` does).
3. Usually the TTL is **lower** the second time, by roughly the number of seconds that have passed: the answer comes from the cache and the TTL counts down. If it goes up instead, the first entry had expired, or a different cache at your provider answered you. You will often find a **CNAME** too: `www.wikipedia.org` is an alias for another name.
4. A **PTR**, for the name `1.1.1.1.in-addr.arpa`. The answer is the name the owner has given to that address (for this service, `one.one.one.one`).

Real names and values change over time: what matters is the kind of answer, not the exact value.

</details>

<a id="a-l44-02"></a>
**Activity · A-L44-02** · a DNS server for the office in Packet Tracer

Suggested file: `L44_dns.pkt`.

1. **The devices.** One **ISR4331** router (`R1-GARAGE`), one **2960** switch, two PCs, and two **Server-PT** devices: `SHOPAPP` and `DNS-OFFICE`.
2. **The addresses.** Connect everything to the switch, leaving the ports in VLAN 1. R1 G0/0/1 `192.168.10.161/27`, with `no shutdown`. `SHOPAPP` `192.168.10.170` and `DNS-OFFICE` `192.168.10.172`, both with gateway `.161`. `PC0` `.175` and `PC1` `.176`, gateway `.161`, **DNS `192.168.10.172`**. (In the story, R1 is the DNS server: here the Server-PT takes its place.)
3. **The DNS service.** On `DNS-OFFICE`, *Services* tab → **DNS**: *On*. Add an **A** record `shopapp.rossisgarage.example` → `192.168.10.170`, an **A** record `www.rossisgarage.example` → `203.0.113.200`, and a **CNAME** record `intranet.rossisgarage.example` → `shopapp.rossisgarage.example`.
4. **The internal website.** On `SHOPAPP`, *Services* → **HTTP** turned on (the default page is fine).
5. **From the PCs.** *Command Prompt*: `nslookup shopapp.rossisgarage.example`, then `ping shopapp.rossisgarage.example`. In the *Web Browser*: `http://intranet.rossisgarage.example`.
6. **From the router.** `ip domain-lookup`, `ip name-server 192.168.10.172`, then `ping shopapp.rossisgarage.example`. Add `ip host printer.rossisgarage.example 192.168.10.171` and look at `show hosts`.
7. **In simulation mode.** Filter on **DNS**: run an `nslookup` again from PC1 and click the messages. Which port and which transport?

<details>
<summary>What to expect</summary>

- `nslookup` answers with `192.168.10.170`; the ping works; the browser follows the CNAME and opens the shop server's page.
- From the router, a ping by name first translates the name by asking `192.168.10.172` (on IOS you see this in a line that starts with “Translating”), then shows the `!` characters. In `show hosts`, look for the printer, entered by hand, and the shop server, learned from DNS. The column layout may differ from the one in 44.7.
- In simulation mode: query and response over **UDP**, with destination port **53** toward the server.
- `www.rossisgarage.example` resolves, but the ping gets no reply: `203.0.113.200` does not exist in the lab. This shows that DNS gives you the address, not reachability.

</details>

<a id="a-l44-03"></a>
**Activity · A-L44-03** · a variation without instructions: the storeroom

Go back to the file from A-L44-02. Add the storeroom network, `192.168.10.192/28`, on G0/0/2 of R1 (with the GLC-T module and a second switch), with a PC that gets **everything** from the DHCP server on R1 (L43). Make `ping intranet.rossisgarage.example` work from the storeroom PC.

<details>
<summary>What to expect</summary>

You need: G0/0/2 with `192.168.10.193/28`; the exclusions and a `STOREROOM` pool with `network 192.168.10.192 255.255.255.240`, `default-router 192.168.10.193`, and **`dns-server 192.168.10.172`**; the PC set to DHCP. The DNS server is on a different network: the PC reaches it through the gateway, and the server replies through **its own** gateway (`.161`). If you forget `dns-server`, the PC gets its address but names do not work: “ping by IP yes, by name no”. If the DNS server has no gateway, the queries arrive but the responses do not come back.

</details>

<a id="ct-l44-01"></a>
**Your turn · CT-L44-01** · the bakery's zone

**Bianchi's Bakery** (an invented case) has the domain `bianchibakery.example`. It asks you for the following:

- the website on `www`, hosted at `198.51.100.80` and `2001:db8:b1a::80`;
- `orders.bianchibakery.example` must lead to its page on an outside platform, `bianchi.stores.example`, which may change address without warning;
- mail on `mx1.mail.example`, with `mx2.mail.example` as the backup;
- a TTL of one hour for everything.

Write the records (name, TTL, type, value). Then answer this: the bakery will change its hosting company next month; what do you advise it to do with the TTL of `www`?

<details>
<summary>Solution</summary>

```
www.bianchibakery.example.     3600  IN  A      198.51.100.80
www.bianchibakery.example.     3600  IN  AAAA   2001:db8:b1a::80
orders.bianchibakery.example.  3600  IN  CNAME  bianchi.stores.example.
bianchibakery.example.         3600  IN  MX     10 mx1.mail.example.
bianchibakery.example.         3600  IN  MX     20 mx2.mail.example.
```

The **CNAME** for `orders` means you do not have to chase the platform's addresses. The two **MX** records have different preferences: the lowest value is the main server. Any pair of numbers with a lower one for `mx1` is fine. For the move: lower the TTL of `www` (for example to 300 seconds) **at least one hour ahead**, so that every copy stored with the old TTL has time to expire (doing it the day before is easier and safer); change the A and AAAA records on the day of the move; after a few days, raise the TTL back to 3600. This way the caches forget the old address in a few minutes instead of an hour. A good answer could also add an A record for the domain without `www`, if the bakery wants that to work too.

</details>

---

<a id="l44_9"></a>
## 44.9 Explain it in your own words

<a id="e-l44-01"></a>
**Explain it in your own words · E-L44-01** · *open answer*

Answer the first two lines on Marta's sheet in 6–8 lines: why she saw the old website at the garage and why the mail was bouncing. Use the words list, memory, expire, and mail.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that DNS is a **list** that translates names into addresses, and that whoever receives an answer keeps it in **memory** (the cache);
- explains that the owner decides when each entry will **expire**, and that at the garage the old entry had not expired yet;
- explains that there is a special entry for **mail**, that it was missing, and that without it the messages went to the website's server.

**Example:** “The Internet finds websites through one big list of names, spread over many servers. To avoid asking every time, whoever gets an answer keeps it in memory until it expires, and the owner of the name decides how long that takes. The agency had set it to one day. At the garage, our server had noted down the address of the temporary page before the change, and it kept using it because the entry had not expired. At your home nobody had noted it down, so you saw the new website right away. For mail, the list needs an entry that says ‘deliver this domain's mail to that server’. It was missing, so the messages tried to go to the website's server, which does not accept them. The provider has added it.”

</details>

---

<a id="l44_r2"></a>
## Summary

- **DNS** translates names into addresses (and more). Names form a **tree**: root, **TLD**, domain, names. You read an **FQDN** from right to left. Each **zone** has its own **authoritative** servers; **delegations** connect the levels.
- **Resolution:** the client sends a **recursive** query to its server; the recursive server sends **iterative** queries to the root, the TLD, and the authoritative server, receiving **referrals** until it gets the answer.
- **Cache and TTL:** whoever receives an answer keeps it for the **TTL** (in **seconds**, decided by the owner of the zone); this includes negative answers. Before you change an address, lower the TTL. `ipconfig /displaydns`, `ipconfig /flushdns`.
- **Records:** **A** (IPv4), **AAAA** (IPv6), **CNAME** (alias), **MX** (mail, lowest preference = first), **NS** (authoritative servers), **PTR** (reverse, `in-addr.arpa`), **SOA** (the zone's data), **TXT** (text, SPF).
- **Transport:** **UDP 53** for normal queries and responses; **TCP 53** for large responses and zone transfers.
- **Tools:** `nslookup` (also with `-type=MX` and an explicit server), `Resolve-DnsName` (PowerShell, `-Type`), `dig` (status, `aa` flag, remaining TTL, server).
- **IOS:** `ip domain-lookup` (on by default; without `ip name-server` it asks by broadcast), `ip name-server`, `ip domain-name`, `ip host`, `show hosts`, `ip dns server` (answers from its table and forwards the rest; it is a service of **that** router, and it stops when the router does). `no ip domain-lookup` or `transport preferred none` to avoid the wait after a mistyped command.

---

<a id="l44_v"></a>
## 44.10 Lesson quiz

Twelve questions; the last four review L43, L22, L21, and L23. Note how sure you are of each answer, then check section 44.11.

<a id="v-l44-01"></a>
### V-L44-01 · matching

Match each record type with its function.

| Record | Function |
| --- | --- |
| 1. AAAA | a. Identifies the server that receives the domain's mail |
| 2. CNAME | b. Translates an address into a name |
| 3. MX | c. Translates a name into an IPv6 address |
| 4. PTR | d. Identifies the zone's authoritative servers |
| 5. NS | e. Makes one name an alias for another name |

<a id="v-l44-02"></a>
### V-L44-02 · single choice

Which name is queried for the reverse resolution of `192.168.10.170`?

- **A.** `192.168.10.170.in-addr.arpa`
- **B.** `170.10.168.192.in-addr.arpa`
- **C.** `170.10.168.192.ip6.arpa`
- **D.** `in-addr.arpa.192.168.10.170`

<a id="v-l44-03"></a>
### V-L44-03 · read an output

```
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
rossisgarage.example.  3600  IN  MX  10 mail.provider.example.
;; SERVER: 203.0.113.11#53(203.0.113.11) (UDP)
```

What type of record was requested? Is the response authoritative? What does this tell you about the server `203.0.113.11`?

<a id="v-l44-04"></a>
### V-L44-04 · true or false, with reasons

“DNS uses only UDP, because the queries are short.”

<a id="v-l44-05"></a>
### V-L44-05 · scenario

From Giorgio's PC, `ping 192.168.10.170` gets replies, but `ping shopapp.rossisgarage.example` gives “Ping request could not find host”. `ipconfig /all` shows “DNS Servers: 203.0.113.53”. What is the most likely cause, and where do you fix it?

<a id="v-l44-06"></a>
### V-L44-06 · single choice

Which of these is a **recursive** query?

- **A.** Marta's PC asks R1 for the address of `www.rossisgarage.example`, and expects the final answer.
- **B.** The provider's server asks a root server who manages `.example`.
- **C.** The provider's server asks `ns1.provider.example` for the `www` record.
- **D.** A secondary server copies the zone from the primary.

<a id="v-l44-07"></a>
### V-L44-07 · find the mistake

On a router with `no ip domain-lookup` (left over from the lab), a colleague adds:

```
ip name-server 203.0.113.53
ip host shopapp.rossisgarage.example 192.168.10.170
ip dns server
```

The PCs that use the router as their DNS server can resolve `shopapp.rossisgarage.example`, but not Internet websites. What is missing?

<a id="v-l44-08"></a>
### V-L44-08 · multiple choice (more than one correct answer)

A record has a TTL of 86400. Which statements are true? Select all the correct answers.

- **A.** A server that receives it can keep it in its cache for up to 24 hours.
- **B.** The record crosses at most 86400 routers.
- **C.** If the owner changes the record, anyone who has it in a cache may see the old value until it expires.
- **D.** `ipconfig /flushdns` on the PC also clears the cache of the company's DNS server.
- **E.** In `dig`, if you repeatedly query a server that has it in its cache, the TTL shown goes down.

<a id="v-l44-09"></a>
### V-L44-09 · review L43 · single choice

You have changed `dns-server` in the DHCP pool. When do PCs that are already on receive it?

- **A.** Right away: the router sends the new value to everyone.
- **B.** Never: a PC keeps the first DNS server it received forever.
- **C.** At the next lease renewal, or right away with a forced renewal (`ipconfig /renew`).
- **D.** Only after the router restarts.

<a id="v-l44-10"></a>
### V-L44-10 · review L22 · single choice

Which port and transport do normal DNS queries use, and which ports does DHCP use?

- **A.** DNS TCP 53; DHCP TCP 67/68
- **B.** DNS TCP 443; DHCP UDP 68/69
- **C.** DNS UDP 67; DHCP UDP 53
- **D.** DNS UDP 53; DHCP UDP 67/68

<a id="v-l44-11"></a>
### V-L44-11 · review L21 · single choice

`ping www.rossisgarage.example` gives “Request timed out.” four times, but the first line says “Pinging www.rossisgarage.example [203.0.113.200]”. What do you know about DNS?

- **A.** DNS is not working.
- **B.** DNS worked: the name was translated; the problem, if there is one, is somewhere else.
- **C.** DNS must have given a wrong address.
- **D.** DNS only works with IPv6.

<a id="v-l44-12"></a>
### V-L44-12 · review L23 · single choice

On the diagnostic station (Linux), which command shows the DNS server the system is actually using?

- **A.** `ip route`
- **B.** `ipconfig /all`
- **C.** `ip neigh`
- **D.** `resolvectl status`

---

<a id="l44_s"></a>
## 44.11 Explained solutions

<a id="s-v-l44-01"></a>
### Solution V-L44-01

**1–c, 2–e, 3–a, 4–b, 5–d.** Reread T-L44-01 in [44.5](#l44_5).

<a id="s-v-l44-02"></a>
### Solution V-L44-02

**Correct answer: B.**

- **A.** The octets go in **reverse order**: a name goes from the specific to the general, an address from the general to the specific.
- **B.** Correct.
- **C.** `ip6.arpa` is for IPv6.
- **D.** The suffix goes at the end, as in every name.

Reread [44.5](#l44_5).

<a id="s-v-l44-03"></a>
### Solution V-L44-03

The domain's **MX** record. The response is **authoritative**: the **`aa`** flag is there, and the TTL is at its full value (3600). `ra` is missing: the server does not offer recursion. It is therefore an **authoritative** server for `rossisgarage.example`, most likely one of the provider's NS servers (for example `ns1.provider.example`), not a recursive server for clients. Reread [44.6](#l44_6).

<a id="s-v-l44-04"></a>
### Solution V-L44-04

**False.** Normal queries use UDP, but DNS also uses **TCP, port 53**: when a response is too large (it arrives truncated and the client asks again over TCP) and for zone transfers between authoritative servers. Reread [44.3](#l44_3).

<a id="s-v-l44-05"></a>
### Solution V-L44-05

The PC uses the **provider's** server for DNS, and that server does not know the internal name `shopapp.rossisgarage.example` (only R1 knows it, through `ip host`). The network works: this is a DNS problem. If the PC uses DHCP, the fix goes in the **pool** (`dns-server` with R1's address in VLAN 20, `192.168.10.205`), followed by `ipconfig /renew`; if the DNS server was entered by hand on the PC, you fix it on the PC. This is the common mistake from [44.7](#l44_7).

<a id="s-v-l44-06"></a>
### Solution V-L44-06

**Correct answer: A.**

- **A.** Correct: the client wants the final answer and leaves the work to the server.
- **B.** It is iterative: the server accepts a referral.
- **C.** This is iterative too: the last step of the round, the query to the authoritative server.
- **D.** This is a zone transfer, over TCP: not a resolution query.

Reread [44.3](#l44_3).

<a id="s-v-l44-07"></a>
### Solution V-L44-07

**`ip domain-lookup`** is missing: with name resolution turned off, the router answers only with the names in its table (`ip host`) and does not forward the other queries to `203.0.113.53`. Fix: `ip domain-lookup` (and, to avoid the wait after a mistyped command, `transport preferred none` on the lines). Reread [44.7](#l44_7).

<a id="s-v-l44-08"></a>
### Solution V-L44-08

**Correct answers: A, C, E.**

- **A.** Correct: 86400 seconds = 24 hours.
- **B.** The TTL of records is in **seconds**, not routers: that is the TTL of IP packets.
- **C.** Correct: this is the problem with Marta's website.
- **D.** Each cache is independent.
- **E.** Correct: the TTL shown is the time **remaining**.

Reread [44.4](#l44_4).

<a id="s-v-l44-09"></a>
### Solution V-L44-09

**Correct answer: C.**

- **A.** The DHCP server does not “push” anything: it only answers when the client asks.
- **B.** At every renewal the client receives the updated parameters.
- **C.** Correct: the new value arrives with the Ack of the renewal (T1) or of a forced renewal.
- **D.** Restarting the router does not send anything to the clients.

Reread [43.4 in L43](L43_dhcpv4.md#l43_4).

<a id="s-v-l44-10"></a>
### Solution V-L44-10

**Correct answer: D.**

- **A.** DHCP does not use TCP, and DNS uses TCP only for large responses and transfers.
- **B.** 443 is HTTPS (encrypted DNS can use it, but that is not normal DNS); 69 is TFTP.
- **C.** The numbers are swapped.
- **D.** Correct.

Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

<a id="s-v-l44-11"></a>
### Solution V-L44-11

**Correct answer: B.**

- **A.** If DNS were not working, ping would have no address to show: it would say “Ping request could not find host”.
- **B.** Correct: the name was translated. The server may be set not to answer pings (L21), or the problem may be along the way.
- **C.** Nothing suggests that: `203.0.113.200` is indeed the website's address.
- **D.** The translated address is IPv4.

Reread [21.3 in L21](L21_icmp_ping_traceroute.md#l21_3).

<a id="s-v-l44-12"></a>
### Solution V-L44-12

**Correct answer: D.**

- **A.** `ip route` shows the routing table and the gateway.
- **B.** `ipconfig /all` is a Windows command.
- **C.** `ip neigh` shows the neighbor table (ARP).
- **D.** Correct: it shows the DNS server in use for each interface (in `/etc/resolv.conf` you often find only the local go-between, `127.0.0.53`).

Reread [23.4 in L23](L23_client.md#l23_4).

---

<a id="l44_k"></a>
## 44.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L44-01 | Recursive and iterative: who does what? | The client sends a recursive query to its server; the recursive server sends iterative queries to the root, the TLD, and the authoritative server |
| K-L44-02 | What is an authoritative server? | A server that holds the official list of the names in a zone |
| K-L44-03 | What is the TTL of a record? | The number of seconds an answer can stay in a cache, decided by the owner of the zone |
| K-L44-04 | A, AAAA, CNAME? | Name → IPv4; name → IPv6; name → another name (alias) |
| K-L44-05 | MX, NS, PTR? | Mail server (lowest preference = first); authoritative servers; address → name |
| K-L44-06 | Name for the reverse lookup of `203.0.113.200`? | `200.113.0.203.in-addr.arpa` |
| K-L44-07 | DNS transport? | UDP 53 normally; TCP 53 for large responses and zone transfers |
| K-L44-08 | Three tools for querying DNS? | `nslookup`, `Resolve-DnsName`, `dig` |
| K-L44-09 | IOS commands for DNS? | `ip domain-lookup`, `ip name-server`, `ip domain-name`, `ip host`, `ip dns server`, `show hosts` |
| K-L44-10 | What happens in IOS with domain-lookup on and no name-server? | Queries go out as broadcasts to 255.255.255.255 (a wait after a mistyped command) |

---

<a id="l44_f"></a>
## Lesson sources

- P. Mockapetris, *Domain Names: Concepts and Facilities*, RFC 1034, and *Domain Names: Implementation and Specification*, RFC 1035, 1987.
- M. Andrews, *Negative Caching of DNS Queries*, RFC 2308, 1998.
- S. Thomson et al., *DNS Extensions to Support IP Version 6*, RFC 3596, 2003 (AAAA, `ip6.arpa`).
- J. Dickinson et al., *DNS Transport over TCP: Implementation Requirements*, RFC 7766, 2016.
- J. Klensin, *Simple Mail Transfer Protocol*, RFC 5321, 2008, § 5.1 (MX and fallback to the A record).
- P. Hoffman et al., *DNS Terminology*, RFC 9499, 2024 (recursive, iterative, stub resolver).
- D. Eastlake, A. Panitz, *Reserved Top Level DNS Names*, RFC 2606, 1999 (`.example`).
- Cisco, *IP Addressing Configuration Guide, Cisco IOS XE 17.x*, DNS chapter (`ip domain lookup`, `ip name-server`, `ip host`, `ip dns server`, `show hosts`).
- Cisco, *IP Addressing Services Command Reference, Cisco IOS XE Release 3SE (Catalyst 3850 Switches)*, `ip domain lookup` entry (new form and hyphenated form), https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/command/ipaddr-xe-3se-3850-cr-book/ipaddr-xe-3se-3850-cr-book_chapter_01.html.
- Microsoft documentation for `nslookup` and `Resolve-DnsName`; BIND 9.20 documentation (`dig`).
- Cisco Packet Tracer, online help: the router's DNS commands, https://tutorials.ptnetacad.net/help/default/CLI_routerIOS15.htm, and the DNS service on the Server-PT, https://tutorials.ptnetacad.net/help/default/config_servers.htm.
- Cisco, official exam topics for 200-301 v2.0: objective 4.4.

The outputs are reconstructed for this story and shortened; the `nslookup` labels change with the language of Windows, and the version of `dig` varies between systems. The domain `rossisgarage.example`, the provider's servers, and the `calendar.example` platform are fictional. Bianchi's Bakery is an invented case.

---

[← Lesson 43 · DHCPv4](L43_dhcpv4.md) · [Contents](../README.md#contents) · [Lesson 45 · NAT and PAT →](L45_nat.md)
