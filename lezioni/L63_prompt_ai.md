<a id="l63"></a>
# Lesson 63 · Asking AI for help

*Part IX · The modern network*

| | |
| --- | --- |
| **Time** | About an hour and a half. The natural break is after section 63.4. |
| **You need** | Paper and pencil. Packet Tracer for the lab. An AI assistant is optional: you can do the whole lesson without one. |
| **Before this lesson** | [L46 Syslog and clocks](L46_syslog_ntp.md), [L56 Extended ACLs](L56_acl_estese.md), and [L61 Ways of managing a network](L61_gestione_rete.md). |
| **CCNA v2.0 exam** | 5.2: choose a prompt to send to a generative AI system for a networking task, taking into account data classification, output format, persona, and instructions. |

**By the end of this lesson, you will be able to:**

1. explain in simple words what a **generative AI** model does and why it can make things up;
2. recognize and write the parts of a good **prompt**: instructions, context, persona, output format;
3. **classify data** and decide what must never leave the company;
4. **anonymize** a configuration without destroying its meaning;
5. **verify** an answer before a command touches the network.

---

<a id="l63_1"></a>
## 63.1 Today's problem: “just ask the AI”

Giorgio, in the storeroom, has a small request. He would like to print delivery notes from his tablet on the office printer, `192.168.10.171`. Today he can't: the ACL `STOREROOM-IN`, which you wrote in L56, lets traffic through to the office only if it is for the shop software.

Marta has read an article, and she has a suggestion:

> “Paste everything into one of those assistants, the whole configuration, and have it tell you what to change. Two minutes and we're done.”

The technician raises an eyebrow: “Getting help is fine, I use it too. But there are two problems in that sentence. The first is *everything*. The second is *we're done*. Let's try it with this very request: you already found the right entry on paper in L56, so you are able to **judge** the answer.”

Then the technician takes out a sheet of paper and shows you **three ways** to make the same request. Only one is good. By the end of the lesson you will be able to say which one, why, and what to do **after** you receive the answer.

<a id="l63_p"></a>
### Take a guess

<a id="p-l63-01"></a>
**Take a guess · P-L63-01** · *prediction*

You ask an AI assistant for a rarely used Cisco command. It answers with confidence, and the syntax looks perfectly believable. But the command does not exist. Why can this happen?

- **A.** The assistant looked it up in an old manual and copied it wrong.
- **B.** The assistant does it on purpose, to check whether you are paying attention.
- **C.** The assistant produces the most plausible text, and plausible does not mean true.
- **D.** It is a rare fault: if you type the same question again, the second answer is right.

<a id="p-l63-02"></a>
**Take a guess · P-L63-02** · *prediction*

You have to send a piece of configuration to a public AI service. Which line is the most dangerous to paste?

- **A.** `switchport mode trunk`
- **B.** `tacacs server SRV-MGMT` with the line `key 7 …` under it
- **C.** `spanning-tree mode rapid-pvst`
- **D.** `description Office printer`

The answers will come in sections 63.2 and 63.4.

<a id="l63_r"></a>
### What you need to know already

<a id="r-l63-01"></a>
**Quick check · R-L63-01**

In an extended ACL, in what order does the router read the entries, and what happens after the first one that matches?

<details>
<summary>Feedback</summary>

It reads them **from top to bottom**, in order of sequence number. At the **first** entry that matches, it stops and does what that entry says. This is why the right entry in the wrong place can be completely useless. If you got stuck, reread [55.2 in L55](L55_acl_standard.md#l55_2) and [56.2 in L56](L56_acl_estese.md#l56_2).

</details>

<a id="r-l63-02"></a>
**Quick check · R-L63-02**

What is the difference between a password written with `secret` and one written with type 7 encryption?

<details>
<summary>Feedback</summary>

`secret` saves a **hash**: you cannot go directly from the stored value back to the password. **Type 7** only disguises the password: anyone who reads the string can recover the password in a moment. If you got stuck, reread [25.3 in L25](L25_configurazione_base_ssh.md#l25_3).

</details>

<a id="r-l63-03"></a>
**Quick check · R-L63-03**

In a syslog message, which part tells you how serious the problem is?

<details>
<summary>Feedback</summary>

The digit between the *facility* and the short name: in `%LINK-3-UPDOWN` it is the **3** (*error*). The lower the number, the more serious the problem. If you got stuck, reread [46.3 in L46](L46_syslog_ntp.md#l46_3).

</details>

---

<a id="l63_2"></a>
## 63.2 What a generative model really does

**AI** stands for *artificial intelligence*. **Generative AI** is the family that **produces** new content: text, images, code, configurations. The assistants that answer you in writing use a **large language model** (**LLM**): a program that, during its training, read enormous amounts of text and learned which words tend to follow which others.

The text you send it is called a **prompt**. The model reads it and builds the answer one small piece at a time, choosing a **probable** continuation each time. That is no small thing: to continue a sentence about ACLs well, it must have “digested” a huge number of ACLs. But this mechanism has four practical consequences.

1. **It can make things up.** When it has no solid information, the model still produces a well-written sentence. This is called a **hallucination**: false content, presented in the same tone as true content.
2. **It does not see your network.** It knows only what is in the prompt. If you do not tell it that there is a second router, it cannot remind you: at best, it will ask.
3. **It has learned only up to a certain date.** It may not know about versions and commands released later, unless the service also consults up-to-date documents.
4. **It does not always answer the same way.** The same question can give two different answers. Trying again is not a check.

Here is the answer to **P-L63-01**: it is **C**. The model looks for plausible text, and an invented command with the right form is extremely plausible. It is not making mistakes while copying from a manual (**A**): in general, it is not copying from anywhere. It is not testing you (**B**). And asking the question again (**D**) can give you a different error, or the same one, repeated with the same confidence.

> **Under the hood · Tokens and the context window.** The model does not work directly on words but on **tokens**, pieces of text that are a few letters long on average: a short, common word can be a single token, while a long or rare one is split into several. The number of tokens it can keep in view during a conversation is called the **context window**. If you paste a configuration of ten thousand lines, part of it may be left out, or may count for little. This is one more reason to send **only the piece you need**.

This does not mean that AI is useless. It means that it suits tasks where **you can check** the result:

| Task | Suitable? | Why |
| --- | --- | --- |
| Explain a log message | yes | you compare it with the documentation and with the `show` commands |
| Write the **draft** of an ACL or a playbook | yes | you read it line by line and try it in the lab |
| Summarize a hundred anonymized log lines | yes, with care | it can skip the decisive line: keep the original |
| Say whether the trunk is up **right now** | no | it does not see the switch: `show interfaces trunk` tells you |
| Decide whether to shut down the router on a Friday afternoon | no | it is Marta's decision, and so are the consequences |

<a id="q-l63-01"></a>
**Stop and try · Q-L63-01** · *single choice*

An assistant has given you a command you do not know. What is the most reliable way to find out whether it exists on your switch?

- **A.** Look it up in the command reference for your version and try it with `?` on a lab device.
- **B.** Ask the same assistant: “Are you sure?”
- **C.** Ask the question three times and keep the most frequent answer.
- **D.** Check that the syntax looks like the syntax of other commands.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: the command reference and the built-in IOS help are sources that are **independent** of the model.
- **B.** It may confirm an error, or “correct” a right answer just because you showed some doubt.
- **C.** A plausible error can also be the most frequent one.
- **D.** Looking similar is exactly what the model is best at imitating.

</details>

---

<a id="l63_3"></a>
## 63.3 Anatomy of a good prompt

Imagine giving a job to a brilliant colleague who arrived five minutes ago and has never seen the garage. If you say “fix the printer”, they will ask questions or, worse, start guessing. They need four things, and a model needs the same four.

<a id="t-l63-01"></a>
**Table 63.1 · T-L63-01** · the four parts of a prompt, plus one rule

| Part | Question it answers | Example for Giorgio's printer |
| --- | --- | --- |
| **Instructions** | What exactly must the model do? What must it **not** do? | “Propose the entry to add. Do not change the existing entries.” |
| **Context** | What is the situation? What data does the model need? | the current ACL, where it is applied, the device, the version |
| **Persona**, or role | With what expertise, and for what reader? | “Act as a Cisco network administrator explaining to a beginner.” |
| **Output format** | In what form do you want the answer? | “First the block of commands, then a table explaining it line by line.” |
| *Rule:* **data classification** | What **am I allowed** to send to this service? | names and addresses replaced, no secrets |

The first four are parts of the **text**. The fifth is different: it is a filter you apply **before** you press Enter, and the exam topics put it on the same level as the others. Section 63.4 is all about it.

A few remarks on each one.

**Instructions.** Use a precise verb: *explain*, *compare*, *list*, *propose a draft*. Write the **limits** too, for example “if you are missing information, ask for it instead of assuming it”. This is one of the most useful sentences you can add: it does not eliminate made-up content, but it helps you see where the model is unsure.

**Context.** Not much, but the right information. For an ACL, you need only the ACL, the interface, the direction, the device model, and the software version. The whole *running-config* is not needed, and it increases the risk.

**Persona.** It guides the **tone** and the **level** of the answer: “answer an expert” and “answer Marta, who is not a technician” give different texts. It does not add knowledge the model does not have. Writing “you are the world's greatest expert” does not make an invented command real.

**Format.** A table, a numbered list, a block of commands without comments, a JSON document with certain keys ([L62](L62_ansible.md#l62_3)). The right format saves you time and, above all, makes the answer **easy to check**.

<a id="f-l63-01"></a>
**Figure 63.1**

![A sheet divided into four parts, persona, instructions, context, and format, passes through a gate called data classification. The gate holds back passwords, keys, and public addresses; only then does the sheet reach the AI service.](../figure/L63/F-L63-01.svg)

A well-made prompt has recognizable parts. Data classification is not part of the text: it is the gate that everything goes through before you send it.

<a id="q-l63-02"></a>
**Stop and try · Q-L63-02** · *matching*

Match each sentence with the part of the prompt it belongs to.

| Sentence | Part |
| --- | --- |
| 1. “Answer with a table: message, meaning, check to do.” | a. Persona |
| 2. “Act as an instructor who prepares students for the CCNA.” | b. Instructions |
| 3. “The switch is a Catalyst 9200 with IOS XE 17; the port connects a phone.” | c. Output format |
| 4. “Explain the messages and do not propose configuration changes.” | d. Context |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–d, 4–b.**

Sentence 1 says in what **form** you want the answer. Sentence 2 chooses **who** is speaking. Sentence 3 describes the **situation**. Sentence 4 says **what to do**, and what not to do: a prohibition is an instruction too.

</details>

<a id="es-l63-01"></a>
**Worked example · ES-L63-01** · from a vague line to a prompt

Starting point: “What does this log mean?”, with forty lines pasted in.

1. **What is the task?** Not “understand the log”, but “explain **one** message to me and tell me what to check”. Instruction: *explain the message and give three possible causes, starting with the most likely*.
2. **What context is needed?** The message, the type of device, what is connected to that port. Not the other thirty-nine lines.
3. **For whom?** For someone studying for the CCNA. Persona: *networking instructor*.
4. **In what form?** *A table with the cause and the `show` command to check it*. That way, every row of the answer comes with its own check.
5. **What do I remove?** The switch's name, the port description, and the username if there is one.

Result:

```
Act as a networking instructor who prepares students for the CCNA.
Explain in simple words the syslog message shown below.
Context: Cisco Catalyst switch with IOS XE; the port connects
an IP phone with a PC behind it.
  %PM-4-ERR_DISABLE: psecure-violation error detected on Gi1/0/8,
  putting Gi1/0/8 in err-disable state
Answer with a table: possible cause, why, show command
to check it. Three rows at most, starting with the most likely.
Do not propose configuration commands. If you are missing
information, ask for it.
```

Notice that the instruction “do not propose configuration commands” is not there just to be fussy: right now you want to **understand**. Turning a port back on before you understand why it went down is the mistake from [57.5 in L57](L57_port_security.md#l57_5).

---

<a id="l63_4"></a>
## 63.4 Classifying data: what never leaves

When you press Enter, the text leaves the company and arrives on someone else's computers. What happens next depends on the **contract**: some services keep the conversations, some may use them to improve their models, and others promise not to. With a public service used in a hurry, usually nobody in the company has read those terms.

So the question is not “do I trust AI?”, but “**is this data allowed to be there?**”. *Data classification* means giving every piece of information a label, and every label a rule.

<a id="t-l63-02"></a>
**Table 63.2 · T-L63-02** · four classes of data, applied to the network

| Class | Examples | Public service | Service approved by the company |
| --- | --- | --- | --- |
| **Public** | the syntax of a command, the text of an RFC, the meaning of a syslog message | yes | yes |
| **Internal** | device names, addressing plan, VLANs, descriptions, versions in use | only if **anonymized** | according to company policy |
| **Confidential** | names of customers and employees, logs with usernames, public addresses, diagrams of the defenses | no | only if the policy allows it |
| **Secret** | passwords, **hashes**, TACACS+/RADIUS keys, VPN keys, Wi-Fi passwords, SNMP *community* strings, private keys, API tokens | **never** | **never** |

The names of the classes change from one company to another; the idea does not. If the company has a policy, that policy applies. If it does not have one, ask the person who decides: at the garage, that is Marta.

Here is the answer to **P-L63-02**: it is **B**. The TACACS+ key is a **secret**, and type 7 is reversible: whoever reads the line has the key, and with the key they can try to deceive the system that decides who administers the devices. Lines **A** and **C** are common syntax: on their own, they say nothing about the garage. Line **D** reveals an internal detail, and it should be removed or made neutral, but it does not open any doors.

Now look at an excerpt from a configuration with this in mind. The values are cut on purpose.

```
hostname R1-GARAGE
enable secret 9 $9$…
username emergency privilege 15 secret 9 $9$…
!
tacacs server SRV-MGMT
 address ipv4 192.168.10.234
 key 7 …
!
crypto ikev2 keyring KEYS-VPN
 peer BODYSHOP
  pre-shared-key …
!
interface GigabitEthernet0/0/0
 description WAN to the provider
 ip address 198.51.100.37 255.255.255.252
 ip nat outside
```

- **Secret:** the hash after `enable secret`, the one for the user `emergency`, the TACACS+ key, and the VPN key. A hash cannot be reversed, but whoever has it can try one password after another on their own computer, day and night, without anyone noticing. Treat it like a password.
- **Confidential:** the public address and the name of the emergency user. Together they tell a stranger **where** to knock and **what name** to give.
- **Internal:** the router's name, the address and name of the management server, the name of the other site, and the description.
- **Public:** the structure of the commands.

> **Common mistake · “It's only a private address.”** `192.168.10.234` cannot be reached from the Internet ([14.3 in L14](L14_indirizzi_speciali.md#l14_3)), so it seems harmless. But together with names, roles, and rules, it reveals **how the network is built** and where its management server is. This is the reconnaissance from [53.5 in L53](L53_sicurezza_concetti.md#l53_5), done by you on the attacker's behalf.

> **In the real world · The secret is already out.** If you realize that you have pasted a password or a key into an external service, deleting the conversation **is not enough**: you do not know who has already copied it. Consider the secret lost. **Change** it right away, on every device that uses it, and tell the person responsible. Hiding it is the only truly wrong move.

<a id="q-l63-03"></a>
**Stop and try · Q-L63-03** · *multiple choice (more than one correct answer)*

Which of these items must **never** be pasted into an external service, not even one the company has approved?

- **A.** The `pre-shared-key` line of a VPN
- **B.** The text `show ip interface brief`
- **C.** The hash from `enable secret`
- **D.** The password of the `Rossi-Staff` network
- **E.** The question “what does `spanning-tree portfast` do?”

<details>
<summary>Feedback</summary>

**Correct answers: A, C, D.**

- **A.** Correct: it is the key that protects the tunnel.
- **B.** This is only the **name** of a command, which is public. Its *output*, with real addresses, would be internal data instead.
- **C.** Correct: an attacker can work on a hash for as long as they like, outside your network.
- **D.** Correct: it is a secret, whatever the service.
- **E.** This is a syntax question, with no company data in it.

</details>

> **Break.** If you need one, stop here. When you come back, answer these: what are the four parts of a prompt? What do you do if a secret is already out?

---

<a id="l63_5"></a>
## 63.5 Anonymizing without losing the meaning

Removing secrets is easy: you delete the line, or you write `<REMOVED>`. **Internal** data is trickier, because the model needs it: without addresses, an ACL means nothing. The solution is to **replace** it, not remove it.

Three rules.

1. **Replace consistently.** The same value always becomes the same substitute. If `.170` becomes `.170` in one place and `.20` in another, you have created an error that does not exist in the network.
2. **Preserve the structure.** Prefixes, wildcards, and which network each address belongs to must stay the same. The simplest way is to change the **common part** of the addresses and keep the last octet.
3. **Keep the substitution table yourself**, in a file that stays inside the company. You need it to translate the answer when it comes back.

For the garage, the technician uses this one:

<a id="t-l63-03"></a>
**Table 63.3 · T-L63-03** · the substitution table (it stays in the company)

| Real value | Substitute | What is preserved |
| --- | --- | --- |
| `192.168.10.` | `172.16.50.` | the last octet, and so the `/27`s, the `/28`s, and the wildcards |
| `198.51.100.37` | `203.0.113.5` | the fact that it is a public address |
| `R1-GARAGE` | `ROUTER-A` | the role |
| `STOREROOM-IN` | `ACL-ZONE-B` | the fact that it is a name |
| every secret | `<REMOVED>` | nothing, and that is how it should be |

Why does this work with wildcards? `192.168.10.192 0.0.0.15` goes from `.192` to `.207`. `172.16.50.192 0.0.0.15` goes from `172.16.50.192` to `172.16.50.207`: same size, same boundaries. If you had put `172.16.50.208` in place of `.192`, the network would have changed, and the answer would have been wrong **because of you**.

On a Linux computer, you can leave the mechanical part to `sed`, which finds and replaces text in a file:

```
user@automation:~$ sed -e 's/192\.168\.10\./172.16.50./g' \
    -e 's/R1-GARAGE/ROUTER-A/g' \
    -e 's/STOREROOM-IN/ACL-ZONE-B/g' acl.txt > anonymized_acl.txt
```

The backslashes before the dots are needed because, for `sed`, a dot on its own means “any character”. But `sed` removes only what you told it to remove. **The last check is yours, with your own eyes**: read `anonymized_acl.txt` from start to end.

> **Common mistake · The screenshot.** A picture of the terminal window brings along the prompt with the device name, the title bar with the address, and maybe a password in the line above. Send text, not images: text can be cleaned up.

<a id="cg-l63-01"></a>
**Guided case · CG-L63-01** · cleaning up a log

To see what is blocking Giorgio's tablet, you added `log` to entry 20 of the ACL for a few minutes ([56.6 in L56](L56_acl_estese.md#l56_6)). You want to ask a public service what these lines mean. Complete the anonymized version using table T-L63-03.

```
Dec  9 16:05:41.207 CET: %SEC-6-IPACCESSLOGP: list STOREROOM-IN denied tcp 192.168.10.196(51734) -> 192.168.10.171(9100), 1 packet
Dec  9 16:06:02.514 CET: %SYS-5-CONFIG_I: Configured from console by tech on vty0 (192.168.10.234)
```

1. `… list` **____** `denied tcp` **____**`(51734) ->` **____**`(9100), 1 packet`
2. The second line contains one more item to replace that is missing from the table: **____**
3. Should ports `51734` and `9100` be hidden? **____**

<details>
<summary>Feedback</summary>

1. `list` **`ACL-ZONE-B`** `denied tcp` **`172.16.50.196`**`(51734) ->` **`172.16.50.171`**`(9100), 1 packet`.
2. The **username** `tech`: it becomes, for example, `USER-1`. Add it to the substitution table. And does your question really need the second line? If not, the best way to clean it up is to **not send it**.
3. **No**: `51734` is a temporary port on the client, and `9100` is the port on which many network printers receive data. Without `9100`, the model could not tell that this is a print job.

</details>

<a id="q-l63-04"></a>
**Stop and try · Q-L63-04** · *find the mistake*

A colleague anonymizes like this: `192.168.10.161/27` becomes `10.1.1.1/27`, and `192.168.10.175/27` becomes `10.1.1.60/27`. Then they ask the assistant why the PC cannot reach the gateway. What will happen?

<details>
<summary>Feedback</summary>

In the real network, `.161` and `.175` are in the **same** `/27` (from `.160` to `.191`). In the anonymized version, `10.1.1.1/27` is on the network from `.0` to `.31`, and `10.1.1.60/27` is on the one from `.32` to `.63`: two **different** networks. The assistant will answer, quite rightly, that the gateway is outside the PC's network: a fault created by the anonymization. Keeping the last octet would have been enough to avoid it.

</details>

---

<a id="l63_6"></a>
## 63.6 Three prompts, only one is good

Let's go back to the technician's sheet of paper. The task: allow the storeroom devices to print on the office printer, TCP port `9100`, without opening anything else.

**Prompt 1**

```
I can't print from the storeroom. How do I fix it?
```

**Prompt 2**

```
You are a Cisco expert. This is the complete configuration of our
router R1-GARAGE at Rossi's Garage. Change the ACL so that the
tablets can print on 192.168.10.171, port 9100. Answer only with
the commands.
  [310 lines follow, from the first to the last, with enable secret,
   TACACS+ key, and public address]
```

**Prompt 3**

```
Act as a Cisco network administrator explaining to a colleague
who is just starting out.

Context: router with IOS XE 17. The ACL below is applied
inbound on the subinterface of zone B (172.16.50.192/28).
  ip access-list extended ACL-ZONE-B
   5 permit tcp host 172.16.50.201 host 172.16.50.170
   10 permit tcp 172.16.50.192 0.0.0.15 host 172.16.50.170 eq 443
   20 deny ip 172.16.50.192 0.0.0.15 172.16.50.160 0.0.0.31
   30 permit ip any any

Task: the devices in zone B must be able to print on the
printer 172.16.50.171, TCP port 9100. Nothing else must change.
Propose the smallest change, without rewriting the existing entries.

Format: 1) the block of commands; 2) a table explaining each
part of the new entry; 3) the show commands to verify it.
If you are missing information, ask for it instead of assuming it.
```

Before you read the commentary, decide for yourself.

<a id="q-l63-05"></a>
**Stop and try · Q-L63-05** · *single choice*

Prompt 2 has a persona, a precise task, all the context, and a format. Why is it the **worst** of the three?

- **A.** Because it asks only for the commands, with no explanation.
- **B.** Because it takes secrets and confidential data out of the company, and the damage cannot be undone.
- **C.** Because 310 lines are too many for any model.
- **D.** Because the persona “Cisco expert” is too generic.

<details>
<summary>Feedback</summary>

**Correct answer: B.**

- **A.** This is a real weakness (the answer will be harder to check), but a second message fixes it.
- **B.** Correct: Prompt 1 wastes your time; Prompt 2 gives away your secrets.
- **C.** Many models can read far more than 310 lines. The problem is not how much there is, but **what** is in it.
- **D.** Even a short role can be enough, and it has no effect on security.

</details>

<a id="t-l63-04"></a>
**Table 63.4 · T-L63-04** · the three prompts compared

| | Prompt 1 | Prompt 2 | Prompt 3 |
| --- | --- | --- | --- |
| Instructions | vague | precise | precise, with limits |
| Context | none | too much | what is needed |
| Persona | missing | present | present, with the reader |
| Format | missing | commands only | easy to check |
| Data classification | no data | **violated** | respected |
| Result | generic answer | secrets to change | draft to verify |

Prompt 1 is not dangerous, it is **useless**: the answer will talk about drivers, paper jams, and restarts, because the model cannot know about the ACL. Prompt 3 is the right one. Not because it is the longest: a long prompt can be terrible, and Prompt 2 proves it.

> **On the exam.** Objective 5.2 asks you to **choose** a prompt from several options, and it names four components: **data classification**, **output format**, **persona**, **instructions**. Context is not on the official list, but without context the instructions stay vague. Look at the data first, and immediately rule out any prompt that contains secrets or internal data that has not been anonymized, however well written it is. Among the ones left, look for precise instructions, enough context, a suitable persona, and the format the question asks for.

---

<a id="l63_7"></a>
## 63.7 The answer is a draft: how to verify it

You send Prompt 3. The assistant answers in a confident tone (this answer was written for the lesson, with typical errors):

```
ip access-list extended ACL-ZONE-B
 40 permit tcp 172.16.50.192 255.255.255.240 host 172.16.50.171 eq 9100

To verify: show access-lists ACL-ZONE-B
           show ip access-list test ACL-ZONE-B
```

At first glance it is perfect. Read it the way you would read an apprentice's work.

**First error: the position.** Entry `40` comes after entry `20`, which drops all traffic from the storeroom to the office. The print job goes to `.171`, which is in the office `/27`: entry 20 decides, and entry 40 will never be read for those packets. You need a number **before** 20.

**Second error: the mask instead of the wildcard.** `255.255.255.240` is the subnet mask of a `/28`; the right wildcard is `0.0.0.15` ([55.3 in L55](L55_acl_standard.md#l55_3)). The trap is that IOS **accepts** the entry without complaining. With that wildcard, the router looks only at the last four bits of the address: any address whose last octet is a multiple of 16 matches, and the tablet, `.196`, does **not**.

**Third error: the invented command.** `show access-lists ACL-ZONE-B` exists. `show ip access-list test …` does not: after `show ip access-lists` you type the number or name of the ACL right away, and there is no `test` keyword. It looks right, and that is all.

The correct entry, translated back with the substitution table, is this:

```
R1-GARAGE(config)# ip access-list extended STOREROOM-IN
R1-GARAGE(config-ext-nacl)# 15 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100
R1-GARAGE(config-ext-nacl)# end
R1-GARAGE# show access-lists STOREROOM-IN
Extended IP access list STOREROOM-IN
    5 permit tcp host 192.168.10.201 host 192.168.10.170 (2036 matches)
    10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443 (8412 matches)
    15 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 9100 (36 matches)
    20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31 (127 matches)
    30 permit ip any any (51930 matches)
```

The 36 packets on entry 15 are Giorgio's test delivery note. And there is a **fourth** problem, which nobody can blame on the model: the same ACL is also on `R2-GARAGE` ([56.5 in L56](L56_acl_estese.md#l56_5)), ready for the day R1 stops working. You had not written that in the prompt. The model does not know your network: **you do**. Add the entry there too.

<a id="t-l63-05"></a>
**Table 63.5 · T-L63-05** · the check in five questions

| Question | How you answer it |
| --- | --- |
| 1. Do I **understand** every line? | if not, do not apply it: ask for an explanation or open the documentation |
| 2. Do the commands **exist** in my version? | Cisco command reference, `?` in the lab |
| 3. Does it do **what I asked**, and only that? | trace two or three packets by hand, as in L56 |
| 4. What did the model **not know**? | the second router, the schedules, the dependencies |
| 5. Have I **tried** it, and do I know how to go back? | lab, maintenance window, backup copy of the configuration |

If the answer is almost right, do not start over: **refine** it. “Entry 40 would never be reached, because entry 20 drops the traffic first. Correct the position and use a wildcard.” The second version is usually better. But it must pass the same check as the first.

One last point, which you cannot delegate: whoever applies the command is responsible for it. “The AI told me to” is worth as much as “I read it on a forum”.

<a id="ct-l63-01"></a>
**Your turn · CT-L63-01** · the prompt for the gym

*Invented case.* Aurora Gym has a switch that every night, at around 3 in the morning, logs `%LINK-3-UPDOWN: Interface GigabitEthernet1/0/14, changed state to down`, and a minute later `up`. The turnstile system is connected to that port. The manager has emailed you this material: a week of logs (with the administrators' usernames), the complete *running-config*, and a photo of the rack with its labels.

1. What do you send to a public AI service, and what do you not send?
2. Write the prompt, with the four parts.
3. How will you check the causes it suggests?

<details>
<summary>Solution</summary>

1. You send **two lines** of the log (one *down* and one *up*), with the time and without names, plus the description “access control device”. You do not send the configuration, the usernames, the photo, or the name of the gym.
2. An example:

```
Act as a network technician helping a colleague with a diagnosis.
Context: Cisco Catalyst switch with IOS XE. An access port
connected to an access control device goes down every
night at around 03:00 and comes back up after about a minute:
  03:00:07: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/14, changed
  state to down
  03:01:12: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/14, changed
  state to up
List the possible causes, starting with the most likely, taking into
account how regular the time is.
Format: table with cause, evidence for it, check to do.
Do not propose changes. If you need anything else, ask for it.
```

3. Compare every cause with a fact: `show interfaces GigabitEthernet1/0/14` for the counters and errors, the device's own log, and a question for the turnstile supplier (“does it restart by itself at night?”). The regular time suggests a **scheduled restart** rather than a faulty cable; but until you confirm it, it is only a hypothesis.

A good answer sends little, states the most useful fact (the fixed time), and asks for a format that already includes the checks.

</details>

---

<a id="l63_8"></a>
## 63.8 Lab: try it first, then apply it

<a id="a-l63-01"></a>
**Activity · A-L63-01** · the assistant's draft in Packet Tracer

Put the two entries to the test, the wrong one and the right one. Suggested file: `L63_bozza_acl.pkt`. Packet Tracer does not offer a service on port 9100: we will use a web server and port **80** as a stand-in for the printer.

1. Place an **ISR4331** router (`R1`), two **2960** switches, a PC (`TABLET`), and a **Server-PT** (`PRINTER`). Connect `R1` G0/0/0 to the storeroom switch with `TABLET`, and G0/0/1 to the office switch with `PRINTER`.
2. Addresses: `R1` G0/0/0 `192.168.10.193 255.255.255.240`, G0/0/1 `192.168.10.161 255.255.255.224`, `no shutdown` on both. `TABLET` `192.168.10.196/28`, gateway `.193`. `PRINTER` `192.168.10.171/27`, gateway `.161`; in the *Services* tab, check that **HTTP** is on.
3. From `TABLET`, *Desktop* tab, *Web Browser*: open `http://192.168.10.171`. It works.
4. On `R1`, create the starting ACL and apply it (without entry 5, because there is no label printer here):
   `ip access-list extended STOREROOM-IN`, then `10 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.170 eq 443`, `20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31`, `30 permit ip any any`; finally `interface GigabitEthernet0/0/0` and `ip access-group STOREROOM-IN in`. Try the page again.
5. Add the wrong draft: `40 permit tcp 192.168.10.192 255.255.255.240 host 192.168.10.171 eq 80`. Try again, then `show access-lists`. How did the router write entry 40?
6. Remove the entry (`no 40`) and add `15 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.171 eq 80`. Try again and reread the counters.

<details>
<summary>What to expect</summary>

- In step 4 the page no longer opens, and the counter of entry **20** goes up.
- In step 5 the page **still does not open**, with no error from IOS. A real router usually sets to zero the bits that the wildcard ignores, and entry 40 appears as `permit tcp 0.0.0.0 255.255.255.240 host 192.168.10.171 eq www`; Packet Tracer may show you the address as you typed it. In both cases the clue is the same: `255.255.255.240` in place of the wildcard.
- In step 6 the page opens, and the counter that goes up is that of entry **15**. The ping to `.171` still fails: you opened **only** the port you were asked for.

</details>

<a id="a-l63-02"></a>
**Activity · A-L63-02** · a variation without step-by-step instructions

Write a prompt to get a draft ACL that allows **Marta's PC**, and nobody else in the office, to open an SSH session to a new device in the storeroom. Anonymize, choose the format, then: if you have an approved assistant, send the prompt; if you do not, write the answer yourself with **one hidden error** and pass it to a study partner, or reread it yourself tomorrow. Verify the draft with the five questions in T-L63-05 and in Packet Tracer.

<details>
<summary>What to expect</summary>

The prompt must state: source (a single host), destination (a single host), TCP port 22, interface and direction, and the entries already there. If you did not say **where the ACL is applied**, the answer will have to assume it: this is the most common gap.

Then there is the **return traffic**. If the new device is on the storeroom network, its responses enter the router on the side where `STOREROOM-IN` is applied, and entry 20 drops them: the SSH session does not open, even if the ACL for the traffic from Marta's PC is right. You need an exception in `STOREROOM-IN`, before entry 20, for example `17 permit tcp host <device> eq 22 host <Marta's PC> established` ([56.7 in L56](L56_acl_estese.md#l56_7)). Here `eq 22` comes after the source, because this is the SSH server's response. So include `STOREROOM-IN` in the prompt too, with its interface and direction; at the garage, the entry must also be added on `R2-GARAGE`.

The errors that hide best: source and destination swapped; in the entry for the traffic from Marta's PC, `eq 22` placed next to the source instead of the destination; the entry added after a broader `deny`; `permit ip` instead of `permit tcp`; the implicit `deny` at the end forgotten, which blocks everything else in the office.

One more point you should not miss: Marta's PC gets its address from DHCP. An ACL that refers to it with `host` works only as long as the address stays the same. It is a question the assistant **might** ask you, and one you **must** ask yourself.

</details>

---

<a id="l63_9"></a>
## 63.9 Explain it in your own words

<a id="e-l63-01"></a>
**Explain it in your own words · E-L63-01** · *open answer*

Answer Marta in 5–7 lines: “Why can't I paste in the whole configuration and do what it tells me?” Use the words secret, anonymize, and verify.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- says that the configuration contains **secrets**, and that once they are out they must be changed;
- explains that you send **only the piece you need**, **anonymized**;
- explains that the answer is plausible but may be false, and that the model **does not see** our network;
- ends with the need to **verify** before applying, and with who is responsible.

**Example:** “The configuration contains the keys to our house: passwords, the server's key, the address that leads in from outside. If I paste them into an external service, they are no longer secret and we have to change them all. So I send only the four lines I need, and I anonymize them: fake names and addresses, but with the same structure. The answer is then a draft written by someone who has never seen the garage and who, when they don't know something, makes it up and sounds sure. That is why I verify it myself: I read every line, try it in the simulator, and only then touch the router.”

</details>

---

<a id="l63_r2"></a>
## Summary

- A **generative AI** model produces the most plausible text. It can **hallucinate**, it does not see your network, its knowledge stops at a certain date, and it can answer differently each time.
- A good prompt has **instructions** (with limits), **context** (not much, but the right information), a **persona**, and an **output format**.
- **Data classification** comes before you send anything. **Secrets** (passwords, hashes, keys, community strings) **never** leave; internal data leaves only if it is anonymized or goes to approved services.
- To **anonymize**: consistent substitutions, network structure preserved, substitution table kept inside the company, and a final read-through with your own eyes.
- Once a secret is out, consider it lost: **change** it and tell the person responsible.
- The answer is a **draft**. Five questions: do I understand it? Does it exist? Does it do only what I asked? What did the model not know? Have I tried it, and do I know how to go back? IOS checks the syntax, not the intention: whoever applies the command is responsible for it.

In the next lesson, AI does not just answer: it observes, decides, and **acts**. Today's questions will become much more important.

---

<a id="l63_v"></a>
## 63.10 Lesson quiz

<a id="v-l63-01"></a>
### V-L63-01 · single choice

You want to understand why a port is err-disabled. Which prompt do you send to a public AI service?

- **A.** “The port doesn't work, help.”
- **B.** “Act as a Cisco technician. Here is the complete running-config of SW1-OFFICE: tell me what is wrong.”
- **C.** “Act as the world's greatest networking expert and don't make mistakes: why does a port shut down?”
- **D.** “Act as a Cisco technician. A Catalyst switch shows `psecure-violation` on an access port. List the causes in a table with the show command to check each one.”

<a id="v-l63-02"></a>
### V-L63-02 · single choice

Which part of the prompt is missing here? “Act as a network administrator. On a Catalyst switch with IOS XE 17, port Gi1/0/3 connects a phone. Answer with a numbered list.”

- **A.** The instructions
- **B.** The context
- **C.** The persona
- **D.** The output format

<a id="v-l63-03"></a>
### V-L63-03 · matching

Match each piece of data with its class in T-L63-02.

| Data | Class |
| --- | --- |
| 1. The RADIUS shared key | a. Public |
| 2. The garage's VLAN plan | b. Internal |
| 3. The syntax of `ip nat inside source` | c. Confidential |
| 4. A log with the names of the employees who log in | d. Secret |

<a id="v-l63-04"></a>
### V-L63-04 · put in order

Put the steps in order.

- **A.** Apply the change in an agreed maintenance window, with a copy of the configuration.
- **B.** Choose the piece of configuration you really need.
- **C.** Read the answer line by line and try it in the lab.
- **D.** Remove the secrets and replace names and addresses.
- **E.** Send the prompt with instructions, context, persona, and format.

<a id="v-l63-05"></a>
### V-L63-05 · find the mistake

To let the storeroom (`192.168.10.192/28`) use SSH to `192.168.10.176`, the assistant proposes:

```
ip access-list extended STOREROOM-IN
 25 permit tcp 192.168.10.192 0.0.0.15 host 192.168.10.176 eq 22
```

Entries 5, 10, 20, and 30 are the ones you know. Will it work? Why?

<a id="v-l63-06"></a>
### V-L63-06 · scenario

You discover that yesterday a colleague pasted a configuration containing the TACACS+ key in type 7 into a public service. They have already deleted the conversation. What should the two of you do?

<a id="v-l63-07"></a>
### V-L63-07 · single choice

You want to anonymize `10.20.30.64/26` and preserve the structure. Which substitute works?

- **A.** `172.16.9.0/24`
- **B.** `172.16.9.32/26`
- **C.** `172.16.9.64/26`
- **D.** `172.16.9.64/27`

<a id="v-l63-08"></a>
### V-L63-08 · review L46 · single choice

Which of these syslog messages is the most serious?

- **A.** `%SYS-5-CONFIG_I`
- **B.** `%LINK-3-UPDOWN`
- **C.** `%PM-4-ERR_DISABLE`
- **D.** `%SEC-6-IPACCESSLOGP`

<a id="v-l63-09"></a>
### V-L63-09 · review L61 · single choice

An AI assistant queries a network controller to get data about the devices. Which interface does it use?

- **A.** The controller's *southbound* interface
- **B.** The data plane of the switches
- **C.** The console port of each device
- **D.** The controller's *northbound* interface, usually a REST API

<a id="v-l63-10"></a>
### V-L63-10 · review L62 · single choice

You ask an assistant for the draft of a playbook that **reads** the IOS version from three switches. Which module do you expect to find?

- **A.** `cisco.ios.ios_config`
- **B.** `cisco.ios.ios_command`
- **C.** `cisco.ios.ios_read`
- **D.** `ansible-inventory`

---

<a id="l63_s"></a>
## 63.11 Explained solutions

<a id="s-v-l63-01"></a>
### Solution V-L63-01

**Correct answer: D.**

- **A.** No context, no instructions: the answer will be generic.
- **B.** It sends out a whole configuration, secrets included. Rule it out at once.
- **C.** The exaggerated persona and “don't make mistakes” add no information, and the context is missing.
- **D.** Correct: persona, essential context, instruction, and format; no internal data.

Reread [63.6](#l63_6).

<a id="s-v-l63-02"></a>
### Solution V-L63-02

**Correct answer: A.**

- **A.** Correct: it does not say **what to do**. A list of what?
- **B.** It is there: switch, version, phone on the port.
- **C.** It is there: “network administrator”.
- **D.** It is there: “a numbered list”.

Reread [63.3](#l63_3).

<a id="s-v-l63-03"></a>
### Solution V-L63-03

**1–d, 2–b, 3–a, 4–c.**

The RADIUS key is a secret. The VLAN plan is internal: you can use it only if it is anonymized, or in an approved service. The syntax is public. The log with the names contains personal data: confidential. Reread [63.4](#l63_4).

<a id="s-v-l63-04"></a>
### Solution V-L63-04

**Correct order: B, D, E, C, A.**

Choosing the useful piece first (B) reduces the cleanup work (D). Only the clean text is sent (E). You verify the answer (C) **before** touching the network (A). Reread [63.7](#l63_7).

<a id="s-v-l63-05"></a>
### Solution V-L63-05

**It will not work.** Entry 25 comes after `20 deny ip 192.168.10.192 0.0.0.15 192.168.10.160 0.0.0.31`. The address `.176` is in the office `/27` (from `.160` to `.191`), so the packet matches entry 20 and is dropped. The addresses, wildcard, and port are right: only the **number** is wrong. You need a number **lower than 20** that is still free, for example 17 (15 already belongs to the printer). Reread [63.7](#l63_7).

<a id="s-v-l63-06"></a>
### Solution V-L63-06

Consider the key **lost**: type 7 can be decoded at once, and deleting the conversation does not prove that nobody copied it. So: tell the person responsible, **change the key** on the server and on all the devices (keeping a session open and the local emergency user ready, [54.7 in L54](L54_aaa.md#l54_7)), check which **other** secrets were in the pasted configuration and change those too, and look at the access logs. Finally, write a rule, so that it does not happen again. Reread [63.4](#l63_4).

<a id="s-v-l63-07"></a>
### Solution V-L63-07

**Correct answer: C.**

- **A.** It changes the size of the network.
- **B.** `.32` is not the start of a `/26`: `/26` networks start at 0, 64, 128, and 192.
- **C.** Correct: same prefix, same last octet, same boundaries (from `.64` to `.127`).
- **D.** The prefix is different: half of the hosts would be left out.

Reread [63.5](#l63_5) and [15.6 in L15](L15_subnetting_1.md#l15_6).

<a id="s-v-l63-08"></a>
### Solution V-L63-08

**Correct answer: B.**

- **A.** Level 5, *notification*.
- **B.** Correct: level 3, *error*, the lowest number of the four.
- **C.** Level 4, *warning*.
- **D.** Level 6, *informational*.

Reread [46.3 in L46](L46_syslog_ntp.md#l46_3).

<a id="s-v-l63-09"></a>
### Solution V-L63-09

**Correct answer: D.**

- **A.** The southbound interface goes from the controller **to the devices**.
- **B.** The data plane forwards traffic; it does not offer services to programs.
- **C.** The console is for a person standing in front of the device.
- **D.** Correct: applications talk to the controller through its northbound interface.

Reread [61.4 in L61](L61_gestione_rete.md#l61_4).

<a id="s-v-l63-10"></a>
### Solution V-L63-10

**Correct answer: B.**

- **A.** It is for **changing** the configuration.
- **B.** Correct: it sends `show` commands and collects the output.
- **C.** A plausible but invented name: exactly the kind of error to look for in a draft.
- **D.** It is an Ansible command for looking at the inventory, not a module.

Reread [62.7 in L62](L62_ansible.md#l62_7).

---

<a id="l63_k"></a>
## 63.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L63-01 | What is a hallucination? | False content produced by AI in the same tone as true content |
| K-L63-02 | The four parts of a prompt? | Instructions, context, persona, output format |
| K-L63-03 | What does the persona do, and what does it not do? | It guides tone and level; it does not add knowledge |
| K-L63-04 | What is data classification? | Giving every piece of information a class and a rule about where it can go |
| K-L63-05 | Which data never leaves? | Passwords, hashes, keys, community strings, tokens |
| K-L63-06 | How do you anonymize addresses? | Consistently, preserving prefixes and boundaries; the table stays in the company |
| K-L63-07 | A secret got out: what do you do? | Consider it lost: change it and tell the person responsible |
| K-L63-08 | The five questions about the answer? | Do I understand it? Does it exist? Does it do only that? What did the model not know? Tried and reversible? |
| K-L63-09 | IOS accepts the entry: is it right? | Not necessarily: IOS checks the syntax, not the intention |
| K-L63-10 | The four components named by objective 5.2, and which prompt do you rule out first? | Data classification, output format, persona, instructions. Rule out the one with secrets or internal data that has not been anonymized |

---

<a id="l63_f"></a>
## Lesson sources

- Cisco, official exam topics for 200-301 v2.0, objective 5.2: the four elements to consider are *data classification*, *output format*, *persona*, and *instructions*. Context as a separate part is a teaching choice made for this lesson.
- NIST, *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*, AI 600-1, July 2024 (made-up content, which the document calls *confabulation*; data privacy).
- Cisco, *Security Command Reference* and *Security and VPN Configuration Guide* for IOS XE 17.x (sequence numbers, wildcards, `show access-lists`).
- Cisco Networking Academy, Packet Tracer activity 5.4.13 *Configure Extended IPv4 ACLs - Scenario 2* (ENSA v7 course), university copy at https://sites.radford.edu/~hlee3/classes/itec453_spring2023/CiscoNetworkingAcademy/CCNA_v7_ENSA/ENSA%20v7%20Student%20Packet%20Tracer%20Source%20Files/ (inserting an entry with its own number).
- Anthropic, documentation, *Glossary*, entry *Tokens*: https://platform.claude.com/docs/en/about-claude/glossary (a token can be a word, part of a word, or a character).
- The data classes in Table 63.2 are a common model, not a standard: each company decides the names and the rules.

Aurora Gym is invented. The “assistant's” answer in 63.7 was written for the lesson and does not come from a real product. Counters and times are examples; the passwords and keys are cut on purpose.

---

[← Lesson 62 · Structured data and Ansible](L62_ansible.md) · [Contents](../README.md#contents) · [Lesson 64 · Agentic AI and network assistants →](L64_ai_agentica.md)
