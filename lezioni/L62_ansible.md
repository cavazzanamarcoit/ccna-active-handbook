<a id="l62"></a>
# Lesson 62 · Structured data and Ansible

*Part IX · The modern network*

| | |
| --- | --- |
| **Time** | About two hours, including the labs. The natural place for a break is after section 62.4. |
| **You need** | The Linux VM from A-L60-02, with Internet access to install Ansible. For A-L62-02, one or more **real or virtual** Cisco devices that you can reach over SSH (Packet Tracer is not enough: see 62.10). |
| **Before this lesson** | [L61 Ways of managing a network](L61_gestione_rete.md) (automation, declarative style, idempotency) and [L25](L25_configurazione_base_ssh.md#l25_6) (local users and SSH). |
| **CCNA v2.0 exam** | 5.5: use configuration management tools such as Ansible to run commands. JSON and YAML are the foundation for reading inventories, playbooks, and API responses. |

**By the end of this lesson, you will be able to:**

1. recognize the data types (string, number, Boolean, null, list, object) and read a **JSON** document;
2. read and write a simple **YAML** document and avoid its common mistakes;
3. explain how **Ansible** works: control node, no agents, SSH, inventory, playbook, tasks, and modules;
4. run commands on Cisco devices with **`cisco.ios.ios_command`** and change the configuration with **`cisco.ios.ios_config`**;
5. explain **idempotency** and read the recap that `ansible-playbook` prints.

---

<a id="l62_1"></a>
## 62.1 Today's problem: twenty switches to update

The technician's job for **Valli Supermarkets** (the invented case from L61) starts with a first area: the **central storeroom**, with 5 switches, and **5 stores** with 3 switches each. That makes **20 switches** in all. (The 5 in the storeroom are in addition to the 300 store switches we counted in L61.) The customer asks for two things:

1. to know **which software version** runs on each switch, before planning the upgrades;
2. to have **all** the switches send their syslog messages to the **new server** in the storeroom, `10.20.0.50`.

> “Before I try this on a customer's twenty switches,” says the technician, “I want to try it here, on our own three. We have the `AUTOMATION` VM in VLAN 99 (CT-L60-01): from there it can reach all the switches. The keyboard is yours.”

The plan is the one from L61: write the job **once**, try it on a few devices, then run it on all of them. The tool is **Ansible**. First, though, you need to learn to read the language that Ansible files are written in.

<a id="l62_p"></a>
### Take a guess

<a id="p-l62-01"></a>
**Take a guess · P-L62-01** · *prediction*

To manage the 20 switches with Ansible, what do you have to install **on the switches**?

- **A.** An Ansible agent on every switch.
- **B.** Nothing: the switch only has to accept SSH with a suitable user.
- **C.** Python on every switch.
- **D.** A controller in every store.

<a id="p-l62-02"></a>
**Take a guess · P-L62-02** · *prediction*

You run a playbook that adds one configuration line to the garage's 3 switches. Everything goes well. You run it again right away, unchanged. What happens the second time?

- **A.** Ansible rewrites the line on all three switches and marks them as changed.
- **B.** Ansible reports an error, because the line already exists.
- **C.** Ansible sees that the line is already there, touches nothing, and marks every switch as “already fine”.
- **D.** Ansible deletes the line and writes it again.

The answers come in sections 62.5 and 62.8.

<a id="l62_r"></a>
### What you need to know already

<a id="r-l62-01"></a>
**Quick check · R-L62-01**

What does a switch need so that you can connect to it over SSH with a local user?

<details>
<summary>Feedback</summary>

A **hostname** and a **domain name** (they are used to generate the keys), the **RSA keys**, a **local user** with a password (`username … secret …`), the **vty** lines with `login local` and `transport input ssh`, and a reachable **address** (the management SVI in VLAN 99). Reread [25.6 in L25](L25_configurazione_base_ssh.md#l25_6).

</details>

<a id="r-l62-02"></a>
**Quick check · R-L62-02**

What is the difference between an **imperative** and a **declarative** style of automation? What is idempotency?

<details>
<summary>Feedback</summary>

Imperative: you state **the steps**. Declarative: you state **the final result**, and the tool does only what is missing. Idempotency: applying the same thing several times gives the same result, with no harm done. Reread [61.6 in L61](L61_gestione_rete.md#l61_6).

</details>

<a id="r-l62-03"></a>
**Quick check · R-L62-03**

The `AUTOMATION` VM has the address `192.168.10.236/28`. Does it need the router to reach the SVI of `SW2-STOREROOM` (`192.168.10.227`)?

<details>
<summary>Feedback</summary>

**No**: the hosts of `192.168.10.224/28` go from `.225` to `.238`, so `.236` and `.227` are on the same network, VLAN 99. Reread [CT-L60-01 in L60](L60_virtualizzazione.md#ct-l60-01) and [15.3 in L15](L15_subnetting_1.md#l15_3).

</details>

---

<a id="l62_2"></a>
## 62.2 Data for people, data for programs

Look at this line, which you know well:

```
Fa0/5       on               802.1q         trunking      999
```

You read it with no effort: port, mode, encapsulation, status, native VLAN. A program, instead, has to **guess** where one column ends and the next begins by counting spaces. And if the columns move by one character in a new version of IOS, the program gets it wrong. CLI output is made **for people**.

Programs prefer **structured data**: each piece of information has a **name** (the **key**) and a **value**, and values can contain other values. Here is the same line as a program would write it:

```json
{
  "port": "Fa0/5",
  "mode": "on",
  "encapsulation": "802.1q",
  "status": "trunking",
  "native_vlan": 999
}
```

Now nobody has to count spaces: the value of `native_vlan` is `999`, period. Controller **APIs** (L61) answer in this form, and Ansible reads and writes in this form. Two formats dominate: **JSON** and **YAML**. They describe the **same** data types, written in different ways.

<a id="t-l62-01"></a>
**Table 62.1 · T-L62-01** · data types

| Type | What it is | In JSON | In YAML |
| --- | --- | --- | --- |
| **String** | text | `"SW1-OFFICE"` (always in double quotes) | `SW1-OFFICE` (quotes usually optional) |
| **Number** | integer or decimal | `999`, `2.5` | `999`, `2.5` |
| **Boolean** | true or false | `true`, `false` | `true`, `false` |
| **Null** | “no value” | `null` | `null`, `~`, or nothing |
| **List** (*array*; in YAML *sequence*) | an **ordered** list of values | `[10, 20, 99]` | one `- value` line per item |
| **Object** (in YAML *mapping*; in Python *dictionary*) | a set of **key: value** pairs, where each key appears only once | `{"id": 10, "name": "OFFICE"}` | `id: 10` and `name: OFFICE` on aligned lines |

The two “container” types, list and object, can be nested as you like: a list of objects, an object that contains lists, and so on.

---

<a id="l62_3"></a>
## 62.3 JSON

**JSON** (*JavaScript Object Notation*, pronounced like the name “Jason”) was born for the web and is the typical format of **REST APIs**. The rules are few and **strict**:

- an object goes inside **curly braces** `{ }`, a list inside **square brackets** `[ ]`;
- every key is a **string in double quotes**, followed by `:` and the value;
- items are separated by **commas**, and there is **no comma after the last one**;
- strings need **double** quotes (`"text"`, never `'text'`);
- `true`, `false`, and `null` are written in **lowercase** and **without** quotes (`"true"` would be a string);
- **no comments**;
- spaces and line breaks between items do not matter: they are only there for the reader.

Here is a simplified (invented) response that a controller could give through its northbound API about the first switches of Valli Supermarkets:

```json
{
  "net": "Valli Supermarkets",
  "total": 3,
  "devices": [
    {
      "name": "sw-stor-1",
      "ip": "10.20.0.11",
      "version": "17.12.04",
      "reachable": true,
      "vlan": [10, 20, 99]
    },
    {
      "name": "sw-stor-2",
      "ip": "10.20.0.12",
      "version": "17.09.05",
      "reachable": true,
      "vlan": [10, 20, 30, 99]
    },
    {
      "name": "sw-n01-1",
      "ip": "10.20.1.11",
      "version": "17.09.05",
      "reachable": false,
      "vlan": [10, 99]
    }
  ]
}
```

<a id="es-l62-01"></a>
**Worked example · ES-L62-01** · reading a JSON response

**Question:** what type is the whole document? How many items does `devices` have? Which switch is not reachable? What is the third item in the `vlan` list of the second device?

**The reasoning:**

1. The document starts with `{`: it is an **object**, with three keys: `net` (short for *network*, a string), `total` (a number), and `devices` (a list).
2. `devices` starts with `[`: it is a **list**. Inside there are **3 objects**, separated by commas. This matches `total`.
3. The Boolean `reachable` is `false` only for **`sw-n01-1`**.
4. The second device is `sw-stor-2`; its `vlan` list is `[10, 20, 30, 99]`; the third item is **30**. Careful: programs count from zero, so for a program it is the item with **index 2**. In Python you write `data["devices"][1]["vlan"][2]`.

Notice one detail: `"version": "17.12.04"` is a **string**, not a number. This is on purpose: a version is not a number (what would “17.12.04” be as a decimal?), and the zero in `04` must stay.

> **Common mistake.** Writing JSON “by hand” the way you would write any list: with single quotes, with a comma after the last item, with a capitalized `True` (as in Python), or with a comment to remember what a value means. Any one of these makes the document **invalid**, and the program reading it stops. Checking is easy: `python3 -m json.tool file.json` prints the document neatly formatted if it is valid, or else the error with its line and column.

<a id="q-l62-01"></a>
**Stop and try · Q-L62-01** · *single choice*

Which of these fragments is **valid** JSON?

- **A.** `{'name': 'SW1-OFFICE', 'vlan': [10, 99]}`
- **B.** `{"name": "SW1-OFFICE", "vlan": [10, 99],}`
- **C.** `{"name": "SW1-OFFICE", "vlan": [10, 99], "active": true}`
- **D.** `{"name": "SW1-OFFICE", "vlan": [10, 99], "active": True}`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Single quotes: in JSON, keys and strings need **double** quotes.
- **B.** A comma after the last item: not allowed.
- **C.** Correct: double quotes, no extra comma, lowercase `true`.
- **D.** `True` with a capital letter is Python, not JSON.

</details>

---

<a id="l62_4"></a>
## 62.4 YAML

**YAML** (it rhymes with “camel”; the name is a play on words, *YAML Ain't Markup Language*) describes the same data as JSON, but it is designed for **people who write it by hand**: few brackets, few quotes, and a structure given by **indentation**, as in a table of contents. Ansible uses YAML for its files. The rules:

- an object is a series of `key: value` lines, all with the **same indentation**; the colon must be followed by **a space**;
- a value that contains other keys goes on the following lines, **indented further** (usually 2 spaces);
- a list item is a line that starts with **`- `** (hyphen and space);
- indentation uses **spaces only**: tabs are not allowed;
- `#` starts a **comment**, which runs to the end of the line;
- a document can start with `---` (optional, but playbooks usually have it);
- strings usually do not need quotes; you add them when the value could be read as something else (see the table of mistakes).

Here is the JSON from 62.3 written in YAML. It is **the same** data: a program that reads either one gets exactly the same values.

```yaml
---
net: Valli Supermarkets
total: 3
devices:
  - name: sw-stor-1
    ip: 10.20.0.11
    version: "17.12.04"
    reachable: true
    vlan: [10, 20, 99]
  - name: sw-stor-2
    ip: 10.20.0.12
    version: "17.09.05"
    reachable: true
    vlan: [10, 20, 30, 99]
  - name: sw-n01-1
    ip: 10.20.1.11
    version: "17.09.05"
    reachable: false    # to be checked at the store
    vlan:
      - 10
      - 99
```

Notice three things. Each device starts with `- ` and is an object, whose keys are aligned after the hyphen. The `vlan` list can be written in two ways: on one line in square brackets (the JSON style, which YAML accepts) or with one item per line. And the **versions** are in quotes. `17.12.04` would stay a string even without them, because with two dots it is not a number; but a version written as `17.10` would become the number 17.1, as Table 62.2 explains. If you always add the quotes, you never have to think about it.

<a id="f-l62-01"></a>
**Figure 62.1**

![The same data written in JSON, with curly braces, square brackets, commas, and quotes, and in YAML, with indentation and hyphens. In the middle, the tree they share: an object with the keys net, total, and devices; devices is a list of objects, each with name, ip, version, reachable, and vlan.](../figure/L62/F-L62-01.svg)

The same data in JSON and in YAML, with colors that link the matching objects, lists, and values.

<a id="t-l62-02"></a>
**Table 62.2 · T-L62-02** · common mistakes in YAML (checked with a YAML 1.1 parser, like the one Ansible uses)

| Written like this | What YAML understands | Correction |
| --- | --- | --- |
| `name:SW1` (no space) | the string `"name:SW1"`, not a key | `name: SW1` |
| indentation with a tab | error: character not allowed | spaces only |
| a key indented by 3 spaces among keys indented by 2 | an error, or a structure different from the one you wanted | consistent indentation |
| `description: HV1: trunk` | error: “mapping values are not allowed here” | `description: "HV1: trunk"` |
| `version: 17.10` | the **number** 17.1 | `version: "17.10"` |
| `vlan: 010` | the number **8** (the leading zero means octal notation) | `vlan: 10`, or `"010"` if you need the text |
| `enabled: yes`, `country: NO` | the Booleans **true** and **false** | `true`/`false`; `"NO"` if it is text |
| `msg: {{ name }}` (in Ansible) | error: the opening braces start an object | `msg: "{{ name }}"` |

You will need the last row very soon: in Ansible, **variables** are written `{{ name }}`, and if the value **starts** with `{{`, it must go in quotes.

<a id="q-l62-02"></a>
**Stop and try · Q-L62-02** · *find the mistake*

This YAML fragment is meant to describe two VLANs, each with a number and a name. A program rejects it. Where is the mistake?

```yaml
vlan:
  - id: 10
    name: OFFICE
  - id: 99
     name: MGMT
```

- **A.** `name: MGMT` is indented one space more than `id: 99`.
- **B.** The opening `---` is missing.
- **C.** The VLAN numbers should be in quotes.
- **D.** The hyphens should be aligned with the word `vlan`.

<details>
<summary>Feedback</summary>

**Correct answer: A.**

- **A.** Correct: `name` must be in the same column as `id`, because they are keys of the same object. With one extra space, the parser stops with an error.
- **B.** The `---` is optional.
- **C.** `10` and `99` are fine as numbers: they are numbers.
- **D.** YAML allows you to align the hyphens with `vlan`, but it does not require it, and that is not the problem here.

</details>

<a id="cg-l62-01"></a>
**Guided case · CG-L62-01** · from JSON to YAML

A controller would describe the port toward `HV1` from L60 like this, in JSON. Complete the YAML version.

```json
{"port": "Fa0/5", "trunk": true, "native": 999, "allowed": [10, 99],
 "description": "HV1 trunk: VLAN 10 and 99"}
```

```yaml
port: ____
trunk: ____
native: ____
allowed:
  - ____
  - ____
description: ____
```

<details>
<summary>Feedback</summary>

```yaml
port: Fa0/5
trunk: true
native: 999
allowed:
  - 10
  - 99
description: "HV1 trunk: VLAN 10 and 99"
```

The description **must** be in quotes, because it contains `: ` (a colon and a space). `Fa0/5` can stay without them. `true` has no quotes, because it is a Boolean; `"true"` would be a string.

</details>

> **Break.** If you need one, stop here. When you come back, answer: how do you write a list in JSON and in YAML? Why is it a good idea to put software versions in quotes?

---

<a id="l62_5"></a>
## 62.5 Ansible: how it works

**Ansible** is an *open source* tool (today maintained by Red Hat) for **configuration management** and automation. These are the words to know:

- **Control node**: the computer where Ansible is installed and from which you launch the job. It must run **Linux** or a similar system (macOS is fine; Windows is not, unless you use a VM or WSL). For the garage it is the `AUTOMATION` VM.
- **Managed nodes**: the devices that Ansible works on. For us, switches and routers.
- **Inventory**: the file that lists the managed nodes, divided into **groups**, with their **variables** (address, type of operating system, user, and so on).
- **Playbook**: a YAML file with the job to do. It contains one or more **plays**; each play says **which** nodes to work on (`hosts`) and **what** to do (`tasks`).
- **Task**: one step of the job, with a name that you write and **one module**.
- **Module**: the piece of Ansible that knows how to do one specific thing. For Cisco IOS and IOS XE devices, the modules are in the `cisco.ios` **collection**: `cisco.ios.ios_command` runs commands, `cisco.ios.ios_config` changes the configuration. The long name, with the collection in front, is called the **FQCN** (*fully qualified collection name*).

And the most important word: Ansible is **agentless**. You install nothing on the managed nodes: Ansible connects over **SSH**, as you would, with a user and a password or a key. That gives us the answer to **P-L62-01**: it is **B**. The switches only have to accept SSH (L25) with a suitable user. No agent (**A**: other tools, such as Puppet and Chef, need one, and this is a classic exam difference); no Python on the switches (**C**: on Linux servers Ansible uses the server's own Python, but for network devices the modules run **on the control node**, which sends the commands over SSH); no controller (**D**: the control node is enough, and it can be anywhere, as long as it can reach the switches).

<a id="t-l62-03"></a>
**Table 62.3 · T-L62-03** · Ansible in one table

| Concept | At the garage |
| --- | --- |
| Control node | the `AUTOMATION` VM, `192.168.10.236`, VLAN 99 |
| Managed nodes | `SW1-OFFICE` `.226`, `SW2-STOREROOM` `.227`, `SW3-GARAGE` `.228` |
| Transport | SSH, TCP port 22, user `ansible` |
| Connection type | `ansible.netcommon.network_cli` (a CLI session over SSH) |
| Operating system of the devices | `cisco.ios.ios` |
| Working model | *push*: the control node is the one that connects and pushes the work out |

<a id="f-l62-02"></a>
**Figure 62.2**

![The control node reads the inventory with the three switches and the playbook with the tasks. For each task, it connects to the switches in parallel over SSH, runs the module, and receives a result: ok if nothing changed, changed if it changed the configuration, failed if there was an error. It moves on to the next task when all the switches have finished, and at the end it prints a recap with one line per switch.](../figure/L62/F-L62-02.svg)

`ansible-playbook` reads the inventory and the playbook, connects to the switches over SSH, runs the tasks in order, and collects the results in the recap. The results are examples, chosen to show the three cases: in the runs in 62.7 and 62.8 on the garage's switches, nothing fails.

<a id="q-l62-03"></a>
**Stop and try · Q-L62-03** · *multiple choice (more than one correct answer)*

Which statements about Ansible are true? Select all the correct answers.

- **A.** It connects to Cisco devices over SSH.
- **B.** It requires an agent installed on the switches.
- **C.** The inventory lists the managed nodes, divided into groups.
- **D.** A task uses a module, for example `cisco.ios.ios_command`.
- **E.** The control node can be a Windows PC with no VM and no WSL.

<details>
<summary>Feedback</summary>

**Correct answers: A, C, D.**

- **A.** Correct.
- **B.** Ansible is agentless: it is one of its distinctive features.
- **C.** Correct.
- **D.** Correct.
- **E.** The control node must run Linux or a similar system; on Windows you need a VM or WSL.

</details>

---

<a id="l62_6"></a>
## 62.6 The inventory and variables

On the `AUTOMATION` VM, you create a folder called `ansible-garage` and, inside it, the file `inventory.yml`. You also need a user dedicated to automation, `ansible`, with privilege level 15: this way it goes straight into privileged EXEC mode, and in the logs you can tell what the program did from what a person did. The technician creates it only once, on the AAA server on `SRV-MGMT` (L54), and it works for all the devices; without AAA, you create it on every switch, with `username ansible privilege 15 secret …`. The vty lines accept SSH only from VLAN 99 (`MGMT-VTY`, [55.8 in L55](L55_acl_standard.md#l55_8)): `AUTOMATION`, with its `.236`, is already allowed.

```yaml
all:
  children:
    garage_switches:
      hosts:
        SW1-OFFICE:
          ansible_host: 192.168.10.226
          location: Rossi's Garage, office
        SW2-STOREROOM:
          ansible_host: 192.168.10.227
          location: Rossi's Garage, storeroom
        SW3-GARAGE:
          ansible_host: 192.168.10.228
          location: Rossi's Garage, car lift area
      vars:
        ansible_connection: ansible.netcommon.network_cli
        ansible_network_os: cisco.ios.ios
        ansible_user: ansible
```

Read it from the top:

- `all` is the group that contains everything; `children` lists its subgroups. Here there is one, `garage_switches`. Group names use the underscore: Ansible advises against the hyphen `-` in the names of **groups** (in device names it is perfectly fine).
- Under `hosts` are the three switches. The name is the one you will see in the messages; `ansible_host` says **where** to connect.
- `location` is a **variable of your own**, different for each switch: you will use it in 62.8.
- Under `vars` are the **group variables**, the same for all three: the connection type (`network_cli`, that is, a CLI session over SSH), the operating system of the devices (`cisco.ios.ios`, so that Ansible knows how to talk to IOS), and the user.

And the **password**? **Not** in the file: whoever reads the file should not be able to read the password too. For testing, you have Ansible ask for it at every run with the option `--ask-pass` (or `-k`); in real work, you put it in a file encrypted with **Ansible Vault**, or you use an SSH key. If the user did not have privilege level 15, you would also need the variables for `enable` mode (`ansible_become: true`, `ansible_become_method: enable`, and the password in `ansible_become_password`, encrypted as well).

You check the inventory like this:

```
user@automation:~/ansible-garage$ ansible-inventory -i inventory.yml --graph
@all:
  |--@ungrouped:
  |--@garage_switches:
  |  |--SW1-OFFICE
  |  |--SW2-STOREROOM
  |  |--SW3-GARAGE
```

(The exact look can vary a little between versions of Ansible; `ungrouped` is the automatic group for devices that belong to no group, and here it is empty.)

<a id="q-l62-04"></a>
**Stop and try · Q-L62-04** · *single choice*

In the inventory above, which address does Ansible connect to for `SW2-STOREROOM`, and with which user?

- **A.** The address that DNS gives for the name `SW2-STOREROOM`, with the control node's user.
- **B.** All three addresses, because `vars` applies to the group.
- **C.** `192.168.10.227`, with the user `admin`.
- **D.** `192.168.10.227`, with the user `ansible`.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** DNS would be used if `ansible_host` were missing; here it is present. And the user is given in the group variables.
- **B.** `vars` gives the same variables to every switch in the group, but each one has its own `ansible_host`.
- **C.** No line says `admin`.
- **D.** Correct: `ansible_host` comes from the switch, `ansible_user` from the group.

</details>

---

<a id="l62_7"></a>
## 62.7 The first playbook: running commands

The first request from Valli Supermarkets is to read the versions. You try it on your three switches with the file `versions.yml`:

```yaml
---
- name: Collect the software versions
  hosts: garage_switches
  gather_facts: false

  tasks:
    - name: Run show version
      cisco.ios.ios_command:
        commands:
          - show version
      register: version

    - name: Show the first line
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }}: {{ version.stdout_lines[0][0] }}"
```

Line by line:

- the file contains a **list** of plays (the hyphen before `name`); here there is only one;
- `hosts: garage_switches`: the play works on that group from the inventory;
- `gather_facts: false`: do not collect information about the system automatically (with network devices you usually turn this off, because it is faster);
- `tasks`: the **list** of tasks, run **in order**;
- the first task uses **`cisco.ios.ios_command`**: it connects, sends the commands in the `commands` list (here `show version`), and keeps the output; `register: version` saves the result in a variable called `version`;
- the second task uses the `debug` module, which prints a message. `inventory_hostname` is the switch's name in the inventory; `version.stdout_lines` is a list with **one list of lines for each command**: `[0][0]` is the first line of the output of the first command. The value starts with `{{`, so it is in quotes (T-L62-02).

You run it with **`ansible-playbook`**:

```
user@automation:~/ansible-garage$ ansible-playbook -i inventory.yml versions.yml --ask-pass
SSH password:

PLAY [Collect the software versions] *******************************************

TASK [Run show version] ********************************************************
ok: [SW2-STOREROOM]
ok: [SW1-OFFICE]
ok: [SW3-GARAGE]

TASK [Show the first line] *****************************************************
ok: [SW1-OFFICE] => {
    "msg": "SW1-OFFICE: Cisco IOS XE Software, Version 17.12.04"
}
ok: [SW2-STOREROOM] => {
    "msg": "SW2-STOREROOM: Cisco IOS XE Software, Version 17.12.04"
}
ok: [SW3-GARAGE] => {
    "msg": "SW3-GARAGE: Cisco IOS XE Software, Version 17.12.04"
}

PLAY RECAP *********************************************************************
SW1-OFFICE                 : ok=2    changed=0    unreachable=0    failed=0    skipped=0
SW2-STOREROOM              : ok=2    changed=0    unreachable=0    failed=0    skipped=0
SW3-GARAGE                 : ok=2    changed=0    unreachable=0    failed=0    skipped=0
```

The version number is an example. In the recap, here and later on, the last two columns, `rescued` and `ignored`, are left out. They are always 0 here: they matter in more complex playbooks. Notice three things:

- in the first task, the three switches answer in **no fixed order**: Ansible works **in parallel** (by default on 5 devices at a time, a value called *forks*) and writes each result as it arrives;
- the second task starts only when **all** the switches have finished the first;
- `ios_command` always returns **`ok`**, never `changed`: it is meant for reading, and Ansible does not even try to work out whether the command changed something. So be careful with commands that do have an effect, such as `clear` or `reload`.

> **Common mistake.** Using `ios_command` to configure, for example by putting `logging host 10.20.0.50` in the `commands` list. The module runs commands in privileged mode; it does **not** enter configuration mode. The switch answers with an invalid command error, and the task fails. To configure, use `ios_config`.

---

<a id="l62_8"></a>
## 62.8 Changing the configuration, and idempotency

Now for the change. The garage's syslog already works (L46), and the technician does not want to touch it right away. So you try `ios_config` with a harmless and useful line: the **SNMP location**. In L47 you wrote it only on `R1-GARAGE`; now you put it on every switch, taking it from the `location` variable in the inventory. The file is `location.yml`:

```yaml
---
- name: Standard SNMP location
  hosts: garage_switches
  gather_facts: false

  tasks:
    - name: Write the switch location
      cisco.ios.ios_config:
        lines:
          - snmp-server location {{ location }}
        save_when: modified
```

- **`cisco.ios.ios_config`** compares the lines in `lines` with the switch's *running-config* (the **configuration in use now**) and sends **only the missing ones**, entering configuration mode by itself.
- `{{ location }}` is replaced, switch by switch, with the value from the inventory. Here the value does not **start** with the braces, so you do not need quotes.
- `save_when: modified` saves to the *startup-config* only if the running configuration is different from the saved one. Without this option (the default is `never`), the changes stay only in the running configuration, and a restart would erase them, until someone runs `copy running-config startup-config`. Careful: if someone had left other unsaved changes, `modified` saves those too, and the task shows as `changed`.

Before doing it for real, do a dry run: with `--check`, Ansible tells you **what it would do**, without doing it.

```
user@automation:~/ansible-garage$ ansible-playbook -i inventory.yml location.yml \
    --ask-pass --check
```

The recap shows `changed=1` for every switch: all three would change. Good: you run it without `--check`.

```
PLAY [Standard SNMP location] **************************************************

TASK [Write the switch location] ***********************************************
changed: [SW1-OFFICE]
changed: [SW3-GARAGE]
changed: [SW2-STOREROOM]

PLAY RECAP *********************************************************************
SW1-OFFICE                 : ok=1    changed=1    unreachable=0    failed=0    skipped=0
SW2-STOREROOM              : ok=1    changed=1    unreachable=0    failed=0    skipped=0
SW3-GARAGE                 : ok=1    changed=1    unreachable=0    failed=0    skipped=0
```

`ok=1` counts the tasks that succeeded (including the ones that changed something); `changed=1` counts the ones that **changed** something. When a task with `lines` changes something, Ansible also prints a warning (`[WARNING]: To ensure idempotency…`), left out here: it reminds you to write the lines as they appear in the configuration. It is not an error. `SW1-OFFICE` now has the line `snmp-server location Rossi's Garage, office`.

Then you run it again, unchanged:

```
TASK [Write the switch location] ***********************************************
ok: [SW2-STOREROOM]
ok: [SW1-OFFICE]
ok: [SW3-GARAGE]

PLAY RECAP *********************************************************************
SW1-OFFICE                 : ok=1    changed=0    unreachable=0    failed=0    skipped=0
SW2-STOREROOM              : ok=1    changed=0    unreachable=0    failed=0    skipped=0
SW3-GARAGE                 : ok=1    changed=0    unreachable=0    failed=0    skipped=0
```

That gives us the answer to **P-L62-02**: it is **C**. `ios_config` finds the line already there and **sends nothing**: `changed=0`. This is the **idempotency** from L61, seen live. Ansible does not rewrite the line (**A**: that is what a list of commands sent blindly would do, the imperative style), it does not report an error (**B**), and it does not delete anything (**D**). Thanks to idempotency, you can run a playbook as many times as you like: if one of the lines you want has disappeared from a switch or has been changed, running the playbook again puts it back, and the other switches are not touched.

There is a limit, though: `ios_config` **adds** what is missing; it does **not remove** what should not be there. An extra line that someone typed by hand, for example an old syslog server, stays where it is. To remove it you have to name it, with `no` in front (`no logging host …`). And a line with `no` usually does not appear in the configuration: the module does not “find” it, so it sends the line and reports `changed` at every run.

> **Common mistake.** Abbreviating the commands in `lines`, as you would at the CLI: `snmp-server loc …`, or `int gi1/0/5` in a header line. The switch accepts them, but it writes them out in full in the *running-config*, and `ios_config` compares **the text**: the abbreviated line is never “found”, so the module sends it **at every run** and always reports `changed`. Write the lines exactly as they appear in `show running-config`.

For lines that go **inside** a section (an interface, a line), `ios_config` uses `parents`, the header line of the section. Ansible works on the real switch, so the port name is the real one, not the one in Packet Tracer; and the task goes in a play with `hosts: SW1-OFFICE`, because it concerns only that switch:

```yaml
    - name: Description of the port toward HV1
      cisco.ios.ios_config:
        parents: interface GigabitEthernet1/0/5
        lines:
          - description HV1 trunk VLAN 10 and 99
```

> **On the exam.** Objective 5.5 asks you to **use** Ansible to run commands. Expect to have to recognize: the inventory and its groups; a playbook (play, `hosts`, `tasks`, module name); the difference between `ios_command` (`show` commands and execution) and `ios_config` (configuration); the `ansible-playbook` command; the meaning of `ok`, `changed`, `unreachable`, and `failed`; the fact that Ansible is agentless and uses SSH. Read the names of modules and options carefully: questions often rely on a name that is almost right.

---

<a id="l62_9"></a>
## 62.9 From 3 to 20 switches

Once you have tried it at the garage, the job moves to Valli Supermarkets. Three things change: the inventory, the line to configure, and how cautious you are.

**The inventory.** The Valli switches have regular names in the customer's internal DNS (for example, `sw-n03-2.valli.example` is the second switch in store 3), so you do not need `ansible_host`. Ansible also accepts **ranges**: `[1:5]` means “from 1 to 5”, and `[01:05]` means the same but with two digits.

```yaml
all:
  children:
    storeroom:
      hosts:
        sw-stor-[1:5].valli.example:
    stores:
      hosts:
        sw-n[01:05]-[1:3].valli.example:
  vars:
    ansible_connection: ansible.netcommon.network_cli
    ansible_network_os: cisco.ios.ios
    ansible_user: ansible
```

The group `storeroom` contains 5 switches; `stores` contains 5 × 3 = 15. Total: **20**. The variables are under `all`, so they apply to every switch.

**The line.** The playbook `syslog.yml` adds the new server:

```yaml
---
- name: New syslog server
  hosts: all
  gather_facts: false

  tasks:
    - name: Add the new syslog server
      cisco.ios.ios_config:
        lines:
          - logging host 10.20.0.50
        save_when: modified
```

If there was an old server, it stays configured: the messages will go to **both**. That is handy during the changeover; you remove the old one later, with a second playbook (`no logging host …`).

**Caution.** First `--check` on all the switches, to see how many would change. Then a real run on **a single store**, with `--limit`, and a check by hand that the messages reach the server. Only then, all of them.

```
user@automation:~/valli$ ansible-playbook -i valli.yml syslog.yml --ask-pass --check
user@automation:~/valli$ ansible-playbook -i valli.yml syslog.yml --ask-pass --limit 'sw-n01-*'
user@automation:~/valli$ ansible-playbook -i valli.yml syslog.yml --ask-pass
```

With the default of 5 *forks*, Ansible works on **at most** 5 switches at a time: as soon as one finishes, the next one starts. If they all take the same time, the 20 switches amount to 4 rounds for each task. You can raise the value with `--forks` (or `-f`) if the control node and the network can handle it.

<a id="es-l62-02"></a>
**Worked example · ES-L62-02** · reading a recap that is not all green

The last run ends like this (selected lines):

```
PLAY RECAP *********************************************************************
sw-stor-1.valli.example    : ok=1    changed=1    unreachable=0    failed=0    skipped=0
sw-stor-2.valli.example    : ok=1    changed=0    unreachable=0    failed=0    skipped=0
sw-n01-1.valli.example     : ok=1    changed=0    unreachable=0    failed=0    skipped=0
sw-n04-3.valli.example     : ok=0    changed=0    unreachable=1    failed=0    skipped=0
sw-n05-2.valli.example     : ok=0    changed=0    unreachable=0    failed=1    skipped=0
```

**The reasoning:**

1. `sw-stor-1`: `changed=1`, the line was missing and has been added.
2. `sw-stor-2`: `ok=1`, `changed=0`: the line was already there. Someone had added it by hand: no harm done, the switch is now consistent with the others.
3. `sw-n01-1`: `changed=0` because this was the store used for the trial with `--limit`: already done.
4. `sw-n04-3`: `unreachable=1`, Ansible **could not connect** (switch turned off, store network down, SSH not answering). The switch has not been touched. This is the general meaning of `unreachable`, and the one to remember for the exam. In practice, with network devices and `network_cli`, even a switch that is turned off can show up as `failed`, with a message such as `Operation timed out`.
5. `sw-n05-2`: `failed=1`, the **task failed**. As a rule, Ansible did connect, but something went wrong afterward (for example, the user does not have the privileges to configure, or the switch rejected the command). Because of what we said in point 4, read the message before you decide: it is higher up in the output, on the line that starts with `fatal:`.

**What to do:** fix the two switches (go and look at store 4; read the error for store 5) and **run the same playbook again on all of them**. Thanks to idempotency, the 18 that are already fine will report `ok`, and only the two missing ones will change.

---

<a id="l62_10"></a>
## 62.10 Lab

Packet Tracer cannot act as a managed node for Ansible: its devices live inside the simulator, and your VM cannot reach them over SSH. So the lab has two parts. The first needs **only the VM** and gives you practice with the language; the second needs **real or virtual** IOS or IOS XE devices.

<a id="a-l62-01"></a>
**Activity · A-L62-01** · Ansible on your VM, without devices

1. Install Ansible on the Linux VM. On Ubuntu or Debian, the simplest way is `sudo apt install ansible`; as an alternative, `pipx install --include-deps ansible` gives you a more recent version. Check with `ansible --version` and write down the version.
2. Check that the Cisco collection is there: `ansible-galaxy collection list cisco.ios`. If it is missing: `ansible-galaxy collection install cisco.ios`.
3. Create the file `test.yml`:

```yaml
---
- name: Test on the control node
  hosts: localhost
  connection: local
  gather_facts: false
  vars:
    syslog_server: 192.168.10.234
    switches:
      - SW1-OFFICE
      - SW2-STOREROOM
      - SW3-GARAGE

  tasks:
    - name: Show the syslog server
      ansible.builtin.debug:
        msg: "The {{ switches | length }} switches send their logs to {{ syslog_server }}"
```

4. Check the syntax with `ansible-playbook test.yml --syntax-check`, then run it with `ansible-playbook test.yml`.
5. Break the file on purpose: remove the space after `syslog_server:` and run the syntax check again. Then put it back, and replace two spaces of indentation with a tab. Finally, restore the file.
6. Write the inventory from 62.6 in `inventory.yml` and check it with `ansible-inventory -i inventory.yml --graph`.

<details>
<summary>What to expect</summary>

4. If the syntax is right, the check shows the line `playbook: test.yml` and no errors (the most recent versions may add a confirmation line). Both the check and the run may first print a warning, `[WARNING]`: there is no inventory, so Ansible uses the implicit `localhost`. It is not an error. The run then shows the task with `ok: [localhost]` and the message “The 3 switches send their logs to 192.168.10.234”. The `length` filter counted the items in the list. Recap: `ok=1    changed=0`.
5. Without the space, `syslog_server:192.168.10.234` is no longer a key-value pair but a piece of **text**, and the next line, `switches:`, no longer makes sense at that point: the parser stops with “mapping values are not allowed” and points to the line **after** the wrong one. This is normal: the error only becomes visible there, so always look at the line before it too. With the tab, the YAML parser stops with an error that mentions the character `\t`. In both cases the error gives the line and the column (the exact text varies between versions): get used to reading them.
6. You see the tree of groups from 62.6. If `ansible-inventory` reports an error, it is almost always the indentation.

</details>

<a id="a-l62-02"></a>
**Activity · A-L62-02** · running commands on real or virtual devices

You need at least one IOS or IOS XE device that the VM can reach over SSH. These are the possible routes (conditions and limits change over time, so check them): the free version of **Cisco Modeling Labs**, with a small number of virtual images; an always-on Cisco DevNet **sandbox**, reachable over the Internet; **GNS3** or **containerlab** with Cisco images that you have a license for; a real switch for testing.

1. On the device, set up SSH and a user `ansible` with privilege level 15 (L25), with a sample password. On a shared sandbox you do not create users: use the credentials they give you, and stop at step 3 if the rules do not allow you to change the configuration.
2. Adapt `inventory.yml`: one group with your device and its `ansible_host`.
3. Run `versions.yml` (62.7) with `--ask-pass`.
4. Run `location.yml` (62.8) first with `--check`, then for real, then a second time.
5. On the device, `show running-config | include snmp-server location`.

<details>
<summary>What to expect</summary>

3. An `ok` for the first task, and the message with the first line of `show version`. If the connection fails, first try `ssh ansible@<address>` from the VM. There are two common problems. In the first, the device's key is not among the ones the VM knows, and your version of Ansible does not add it by itself (connect once by hand with `ssh` and accept the key). In the second, Ansible reports that an SSH library for `network_cli` is missing (install `ansible-pylibssh` or `paramiko`, depending on the message).
4. `--check`: `changed=1`. First real run: `changed=1`. Second run: `changed=0`. This is idempotency.
5. The line `snmp-server location …` with the value of the variable. If you added `save_when: modified`, you also find it in `show startup-config`.

</details>

<a id="ct-l62-01"></a>
**Your turn · CT-L62-01** · the SNMP contact, without instructions

The technician wants every switch at the garage to carry the **contact** of the person who manages it as well: the same one already written on `R1-GARAGE` in L47, with the line `snmp-server contact tech@rossisgarage.example`. Write the playbook `contact.yml` for the three switches, so that it saves only when needed, and predict what the recap will show at the first and at the second run. Bonus: where would you put the text of the contact, if one day it had to change for all the switches?

<details>
<summary>Solution</summary>

```yaml
---
- name: Standard SNMP contact
  hosts: garage_switches
  gather_facts: false

  tasks:
    - name: Write the contact
      cisco.ios.ios_config:
        lines:
          - snmp-server contact tech@rossisgarage.example
        save_when: modified
```

First run: `changed=1` on all three (if the line was not there). Second run: `changed=0`, `ok=1` on all three.

**Bonus:** in a **group variable**, in the inventory under the `vars` of `garage_switches` (for example `contact: tech@rossisgarage.example`), and in the playbook the line becomes `snmp-server contact {{ contact }}`. This way you change the text in one place only: it is the beginning of infrastructure as code (L61). If you used `ios_command` instead of `ios_config`, reread the common mistake in 62.7.

</details>

---

<a id="l62_11"></a>
## 62.11 Explain it in your own words

<a id="e-l62-01"></a>
**Explain it in your own words · E-L62-01** · *open answer*

Explain to the technician, in 6–8 lines, why it is safe to run the syslog playbook even on the 18 switches that have already been updated, and why it is still a good idea to try it first with `--check` and on a single store. Use the words idempotency, `changed`, and `ios_config`.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- explains that `ios_config` compares the lines with the running configuration and sends only the missing ones;
- connects this to **idempotency**: the switches that are already fine report `ok` and `changed=0`;
- explains that `--check` and `--limit` are there to find errors **in the playbook** before you multiply them by twenty.

**Example:** “The `ios_config` module does not send the lines blindly: first it looks at the switch's configuration, and then it sends only the lines that are missing. On the 18 switches already updated, it finds the line for the new syslog server and does nothing, and in the recap we see them with `changed=0`. This is idempotency: we can run the same playbook as many times as we want, and the result does not change. But idempotency does not protect us from a wrong playbook: if we had typed the wrong address, it would put that address on twenty switches with the same precision. That is why we first use `--check`, which tells us what would change without touching anything, and then try it for real on a single store.”

</details>

---

<a id="l62_r2"></a>
## Summary

- **Structured data**: keys and values. Types: string, number, Boolean, null, **list**, **object**.
- **JSON**: `{ }` objects, `[ ]` lists, keys and strings in **double** quotes, no trailing comma, lowercase `true`/`false`/`null`, no comments. To check it: `python3 -m json.tool`.
- **YAML**: indentation with **spaces only**, `key: value` with the space, `- ` for lists, `#` for comments. Use quotes when the value could look like something else: versions (`"17.10"`), leading zeros, `yes`/`no`, `: ` inside the text, values that start with `{{`.
- **Ansible**: Linux control node, **agentless** managed nodes, connection over **SSH**. Inventory (groups, `ansible_host`, variables), **playbook** (play → `hosts` + `tasks`), **task** (name + **module**).
- For Cisco IOS: `ansible_connection: ansible.netcommon.network_cli`, `ansible_network_os: cisco.ios.ios`. **`cisco.ios.ios_command`**: runs commands, result always `ok`. **`cisco.ios.ios_config`**: `lines` (and `parents`), sends only what is missing (and does not remove what is extra), `save_when: modified`.
- **`ansible-playbook -i inventory playbook`**, with `--ask-pass`, `--check` (dry run), `--limit` (only some devices), `--syntax-check`. Works in parallel on 5 devices at a time (*forks*).
- Recap: `ok` succeeded, `changed` changed, `unreachable` not reached, `failed` failed. **Idempotency**: the second run gives `changed=0`.

---

<a id="l62_v"></a>
## 62.12 Lesson quiz

Twelve questions; the last four review L61, L60, L25, and L22. Write down how sure you are, then check your answers in section 62.13.

<a id="v-l62-01"></a>
### V-L62-01 · read an output

Look at the JSON in 62.3 and answer: how many VLANs does `sw-n01-1` have? What type is the value of `total`? What is the value of `data["devices"][0]["ip"]`?

<a id="v-l62-02"></a>
### V-L62-02 · single choice

In YAML, what does the line `voice_vlan: 050` become when a YAML 1.1 parser like Ansible's reads it?

- **A.** The string `"050"`.
- **B.** The number 50.
- **C.** The number 40.
- **D.** A syntax error.

<a id="v-l62-03"></a>
### V-L62-03 · find the mistake

This task is meant to add a second NTP server, but it fails on all the switches with an invalid command error. Why? Correct it.

```yaml
    - name: Add the NTP server
      cisco.ios.ios_command:
        commands:
          - ntp server 192.168.10.238
```

<a id="v-l62-04"></a>
### V-L62-04 · single choice

What does `ansible-playbook -i inventory.yml location.yml --check` do?

- **A.** It connects to the switches and says what would change, without changing anything.
- **B.** It checks only the YAML syntax of the playbook.
- **C.** It applies the changes and then checks that they were successful.
- **D.** It checks with ping that the switches are reachable.

<a id="v-l62-05"></a>
### V-L62-05 · matching

Match each Ansible term with its definition.

| Term | Definition |
| --- | --- |
| 1. Inventory | a. The piece of Ansible that knows how to do one specific thing |
| 2. Playbook | b. One step of the job, with a name and a module |
| 3. Task | c. The list of managed nodes, with groups and variables |
| 4. Module | d. The YAML file with one or more plays |

<a id="v-l62-06"></a>
### V-L62-06 · true or false, with reasons

“If I run a playbook with `ios_config` twice in a row, the second time the recap will show `changed=1` on all the switches, because the lines are sent again.”

<a id="v-l62-07"></a>
### V-L62-07 · multiple choice (more than one correct answer)

In which of these YAML lines must the value be **put in quotes** to get the string you want? Select all the correct answers.

- **A.** `version: 17.10`
- **B.** `name: SW1-OFFICE`
- **C.** `msg: {{ inventory_hostname }}`
- **D.** `description: Uplink: to R1`
- **E.** `vlan: 10`

<a id="v-l62-08"></a>
### V-L62-08 · scenario

In the Valli inventory from 62.9, how many switches does the group `stores` contain, and which names match `--limit 'sw-n02-*'`? With the default number of *forks*, how many switches at most does Ansible work on at the same time? And how many rounds does a task on the whole inventory amount to, if every switch takes the same time?

<a id="v-l62-09"></a>
### V-L62-09 · review L61 · single choice

Ansible, with an `ios_config` playbook kept in Git, reviewed, and run regularly to bring the switches back to the desired state, is an example of:

- **A.** device-based management.
- **B.** cloud-based management.
- **C.** infrastructure as code.
- **D.** a controller's southbound API.

<a id="v-l62-10"></a>
### V-L62-10 · review L60 · single choice

The `AUTOMATION` VM runs on `HV1` in VLAN 99. What must be true of port `Fa0/5` on `SW1-OFFICE` for the VM to reach the switches?

- **A.** It must be an access port in VLAN 99.
- **B.** Nothing is needed: VMs do not use the physical port.
- **C.** VLAN 99 must be the native VLAN of the trunk.
- **D.** VLAN 99 must be among the VLANs allowed on the trunk.

<a id="v-l62-11"></a>
### V-L62-11 · review L25 · scenario

`ansible-playbook` fails on `SW3-GARAGE` with an authentication error, while it works on the other two. The switches use **local users**. From the VM, `ssh ansible@192.168.10.228` asks for the password and rejects it. What do you check on the switch? Give two possible causes.

<a id="v-l62-12"></a>
### V-L62-12 · review L22 · single choice

Ansible connects to the switches with `network_cli`. Which transport and port does it use by default?

- **A.** UDP 22
- **B.** TCP 22
- **C.** TCP 23
- **D.** TCP 443

---

<a id="l62_s"></a>
## 62.13 Explained solutions

<a id="s-v-l62-01"></a>
### Solution V-L62-01

`sw-n01-1` has **2** VLANs (`[10, 99]`). `total` is a **number** (3, without quotes). `data["devices"][0]["ip"]` is the `ip` of the **first** device (index 0), `sw-stor-1`: **`"10.20.0.11"`**, a string. Reread [ES-L62-01](#es-l62-01).

<a id="s-v-l62-02"></a>
### Solution V-L62-02

**Correct answer: C.**

- **A.** Without quotes, it does not stay a string.
- **B.** This is the natural guess, and that is exactly the trap.
- **C.** Correct: in YAML 1.1 the leading zero means an **octal** number, and 050 in base 8 is worth 5 × 8 = 40.
- **D.** It is not an error: it is a valid number, just not the one you wanted.

Reread [T-L62-02](#t-l62-02).

<a id="s-v-l62-03"></a>
### Solution V-L62-03

`ios_command` **does not enter configuration mode**: it sends `ntp server …` in privileged mode, where that command does not exist. You need `ios_config`:

```yaml
    - name: Add the NTP server
      cisco.ios.ios_config:
        lines:
          - ntp server 192.168.10.238
```

Reread the common mistake in [62.7](#l62_7).

<a id="s-v-l62-04"></a>
### Solution V-L62-04

**Correct answer: A.**

- **A.** Correct: a dry run, with a recap of what would change.
- **B.** That is `--syntax-check`, which does not connect to anything.
- **C.** That is the normal run, without options.
- **D.** Ansible does not use ICMP ping for this.

Reread [62.8](#l62_8).

<a id="s-v-l62-05"></a>
### Solution V-L62-05

**1–c, 2–d, 3–b, 4–a.** Reread [62.5](#l62_5).

<a id="s-v-l62-06"></a>
### Solution V-L62-06

**False.** `ios_config` compares the lines with the running configuration and sends only the missing ones: the second time nothing is missing, so `changed=0`. The exceptions are **abbreviated** lines, which are never “found”, and lines with **`no`** that do not appear in the *running-config* (the most common case): the module sends them and reports `changed` at every run. Reread [62.8](#l62_8).

<a id="s-v-l62-07"></a>
### Solution V-L62-07

**Correct answers: A, C, D.**

- **A.** Correct: without quotes it becomes the number 17.1.
- **B.** It is already a string: it has no symbols that could mislead the parser.
- **C.** Correct: a value that starts with `{{` goes in quotes.
- **D.** Correct: `: ` inside the value confuses the parser.
- **E.** The number 10 is fine as a number.

Reread [T-L62-02](#t-l62-02).

<a id="s-v-l62-08"></a>
### Solution V-L62-08

`stores` contains **15** switches (5 stores × 3). `--limit 'sw-n02-*'` selects the three switches in store 2: `sw-n02-1.valli.example`, `sw-n02-2.valli.example`, `sw-n02-3.valli.example`. With the default of 5 *forks*, Ansible works on at most **5** switches at the same time; if they all take the same time, the 20 switches amount to 20 ÷ 5 = **4** rounds per task. In reality it does not wait for a round to end: as soon as one switch finishes, the next one starts. Reread [62.9](#l62_9).

<a id="s-v-l62-09"></a>
### Solution V-L62-09

**Correct answer: C.**

- **A.** Nobody is configuring one device at a time by hand.
- **B.** There is no vendor dashboard.
- **C.** Correct: the desired state is in versioned files that are reviewed and then applied by a tool.
- **D.** Here Ansible talks directly to the switches, with no controller.

Reread [61.7 in L61](L61_gestione_rete.md#l61_7).

<a id="s-v-l62-10"></a>
### Solution V-L62-10

**Correct answer: D.**

- **A.** The port is a trunk, because it also carries VLAN 10 for the shop server.
- **B.** This is true only for traffic between VMs on the same host: the switches are outside the host.
- **C.** The native VLAN is still 999: VLAN 99 travels with a tag.
- **D.** Correct: the VM's frames leave the host tagged 99, and the trunk must allow them.

Reread [60.5 in L60](L60_virtualizzazione.md#l60_5).

<a id="s-v-l62-11"></a>
### Solution V-L62-11

The problem is not Ansible: `ssh` by hand fails too. On `SW3-GARAGE`, use `show running-config | include username` to check that the user **`ansible` exists**. Then check that the password is the expected one (maybe the user was created with a different one, or was never created on this switch), and that the vty lines use **`login local`** (with `login` alone, the switch would ask for the password of the lines, not the user's password; with AAA enabled, L54, look at the authentication server). Reread [25.4](L25_configurazione_base_ssh.md#l25_4) and [25.6 in L25](L25_configurazione_base_ssh.md#l25_6).

<a id="s-v-l62-12"></a>
### Solution V-L62-12

**Correct answer: B.**

- **A.** SSH uses TCP, not UDP.
- **B.** Correct: SSH, TCP 22.
- **C.** TCP 23 is Telnet.
- **D.** TCP 443 is HTTPS, used by REST APIs, not by `network_cli`.

Reread [22.5 in L22](L22_tcp_udp.md#l22_5).

---

<a id="l62_k"></a>
## 62.14 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L62-01 | Six data types in JSON and YAML? | String, number, Boolean, null, list, object |
| K-L62-02 | Three mistakes that most often break a JSON document? | Single quotes, a comma after the last item, a capitalized `True` (or a comment) |
| K-L62-03 | Indentation in YAML? | Spaces only, never tabs; the same indentation for the keys of the same object |
| K-L62-04 | Does Ansible need an agent on the switches? | No: it is agentless and uses SSH |
| K-L62-05 | Connection and operating system for IOS in the inventory? | `ansible.netcommon.network_cli` and `cisco.ios.ios` |
| K-L62-06 | `ios_command` and `ios_config`? | The first runs commands (always `ok`); the second configures by sending only the missing lines, without removing the extra ones |
| K-L62-07 | Command to run a playbook? | `ansible-playbook -i inventory.yml playbook.yml` |
| K-L62-08 | `--check`, `--limit`, `--syntax-check`? | Dry run; only some devices; only the syntax |
| K-L62-09 | `unreachable` and `failed`? | It could not connect; the task failed (with `network_cli`, a failed connection can also give `failed`: read the message) |
| K-L62-10 | How many devices in parallel, by default? | 5 (*forks*) |

---

<a id="l62_f"></a>
## Lesson sources

- Cisco, official exam topics for 200-301 v2.0: objective 5.5.
- T. Bray (ed.), *The JavaScript Object Notation (JSON) Data Interchange Format*, RFC 8259, 2017; ECMA-404, 3rd ed., December 2026.
- *YAML Ain't Markup Language*, specifications 1.1 (2005) and 1.2.2 (2021): Booleans and octal numbers differ between the two versions; Ansible uses a YAML 1.1 parser (PyYAML).
- Ansible documentation: *How to build your inventory* (groups, variables, ranges), *Ansible playbooks*, *Validating tasks: check mode and diff mode*, *Network Getting Started*, default value of `forks`.
- Documentation of the `cisco.ios` collection: modules `ios_command` and `ios_config` (`lines`, `parents`, `save_when`); `ansible.netcommon` collection, plugin `network_cli` (cisco.ios 11.7.1, ansible.netcommon 8.8.0).
- Ansible documentation, *Network Debug and Troubleshooting Guide* (connection problems reported as `FAILED!`): <https://docs.ansible.com/projects/ansible/latest/network/user_guide/network_debug_troubleshooting.html>.
- Python documentation, module `json` and `json.tool` (3.15.3).

The JSON and YAML examples in this lesson were checked with Python's `json` and `yaml` (PyYAML 6) modules; the Ansible outputs are reconstructed according to the standard format and may differ in the details between versions. Valli Supermarkets, their addresses `10.20.0.0/16`, and the names `*.valli.example` are invented; the IOS XE versions in the outputs are examples. The garage's `ansible` user is introduced in this lesson.

---

[← Lesson 61 · Ways of managing a network](L61_gestione_rete.md) · [Contents](../README.md#contents) · [Lesson 63 · Asking AI for help →](L63_prompt_ai.md)
