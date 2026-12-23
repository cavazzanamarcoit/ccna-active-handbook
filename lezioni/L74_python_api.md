<a id="l74"></a>
# Lesson 74 · Automation with Python and APIs

*Part XI · Beyond the exam*

| | |
| --- | --- |
| **Time** | About two and a quarter hours. The natural place for a break is after section 74.4. |
| **You need** | Your notebook and the Linux VM from L60 (or your own PC) with Python 3. You do not need any network devices, or even Packet Tracer. |
| **Before this lesson** | [L62 Structured data and Ansible](L62_ansible.md#l62), especially JSON. [L61](L61_gestione_rete.md#l61) (controllers and the northbound API) also helps. You do not need any programming experience. |
| **CCNA v2.0 exam** | Beyond the exam. This lesson builds on two exam objectives: 5.3, the approaches to network management, and 5.5, automation with Ansible. |

**By the end of this lesson, you will be able to:**

1. read an HTTP **request** and **response**: method, address, headers, body, status code;
2. explain what a **REST API** is and choose between GET, POST, PUT, PATCH, and DELETE;
3. treat a **token** like a password;
4. understand, line by line, a short **Python** program that queries a controller and produces a report;
5. predict what happens when something goes wrong, and make sure the program **says so**;
6. describe **NETCONF**, **RESTCONF**, and **YANG**, and when they are used.

---

<a id="l74_1"></a>
## 74.1 Today's problem: the automatic report

Monday, 8:00. The technician sends you a photo of a screen: a table with twenty rows, filled in by hand.

> “Every Monday, Valli Supermarkets wants to know three things about its switches: how many there are, which ones are not responding, and which ones still have the old software. I open the controller's dashboard, look, and copy. Forty minutes. Last week I wrote that a store was up to date, and it wasn't.”

**Valli Supermarkets** is the (invented) customer from L61 and L62: a central storeroom and five stores, with 20 switches in this first area. It has a controller, and the controller **already knows everything**. The Monday job is copying data from one screen to another: the kind of thing that a person does badly and a program does well.

In L61 you saw the right way in, the **northbound API** ([61.4](L61_gestione_rete.md#l61_4)). Today you use it: first you look at how to talk to an API, then you write the program.

“I don't know how to program,” you say. “Even better,” the technician replies. “That way you'll read it slowly.”

<a id="l74_p"></a>
### Take a guess

<a id="p-l74-01"></a>
**Take a guess · P-L74-01** · *prediction*

A program asks the controller for the data of the switch `sw-n99-1`, which does not exist. What does it receive?

- **A.** Nothing: the controller does not reply, and the program keeps waiting.
- **B.** A normal response, with a number that means “not found”.
- **C.** An empty page, identical to the one for a switch with no data.
- **D.** The TCP connection is refused.

<a id="p-l74-02"></a>
**Take a guess · P-L74-02** · *prediction*

The report program runs every Monday at 7:00, on its own. One Monday the controller is turned off. What is the best behavior?

- **A.** Silently reuse last week's data.
- **B.** Write a report that says “0 devices”.
- **C.** Keep trying forever until the controller comes back.
- **D.** Produce no report, and say clearly why.

You will find the answers in sections 74.3 and 74.6.

<a id="l74_r"></a>
### What you need to know already

<a id="r-l74-01"></a>
**Quick check · R-L74-01**

In the JSON from 62.3, which value does `data["devices"][0]["name"]` refer to?

<details>
<summary>Feedback</summary>

`sw-stor-1`. `data["devices"]` is the list, `[0]` is the **first** item (programs count from zero), and `["name"]` is the key inside that object. Reread [62.3 in L62](L62_ansible.md#l62_3).

</details>

<a id="r-l74-02"></a>
**Quick check · R-L74-02**

What does it mean to say that an operation is **idempotent**?

<details>
<summary>Feedback</summary>

That repeating it several times leaves the same result as doing it just once. Today you will find the same idea in the HTTP methods. Reread [62.8 in L62](L62_ansible.md#l62_8).

</details>

<a id="r-l74-03"></a>
**Quick check · R-L74-03**

An application asks the controller for data: is it using the northbound or the southbound API? On which TCP port, if it uses HTTPS?

<details>
<summary>Feedback</summary>

**Northbound**: the controller sits in the middle, and applications talk to it “from above” ([61.4 in L61](L61_gestione_rete.md#l61_4)). HTTPS uses port **443** ([22.5 in L22](L22_tcp_udp.md#l22_5)).

</details>

---

<a id="l74_2"></a>
## 74.2 One question, one answer

**HTTP** (*Hypertext Transfer Protocol*) is the protocol of the web: a client sends a **request**, and a server sends a **response**. So far you have seen it at work delivering web pages. But the one asking can also be a program, and the response can contain **data** instead of a page.

A request has four parts:

<a id="t-l74-01"></a>
**Table 74.1 · T-L74-01** · anatomy of a request

| Part | Example | What it is for |
| --- | --- | --- |
| **Method** | `GET` | what you want to do |
| **Address** (URL) | `https://controller.valli.example/api/devices/sw-n01-1` | which resource you want to do it to |
| **Headers** | `Accept: application/json` | information about the request: preferred format, credentials |
| **Body** | `{"name": "sw-n06-1", …}` | the data you send; a GET usually has none |

The response has a **status code**, its own headers, and a body. Here is a real one, from the fake controller you will use in 74.7:

```
user@labvm:~$ curl -i -H "Authorization: Bearer $CONTROLLER_TOKEN" \
  http://127.0.0.1:8000/api/devices/sw-n01-1
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.10
Date: Wed, 23 Dec 2026 21:25:04 GMT
Content-Type: application/json
Content-Length: 93

{
  "name": "sw-n01-1",
  "ip": "10.20.1.11",
  "version": "17.09.05",
  "reachable": false
}
```

`curl` is a program that makes HTTP requests from the command line. `-i` also shows the response headers, and `-H` adds a header to the request; the backslash `\` at the end of a line means that the command continues on the next line. `$CONTROLLER_TOKEN` stands for a secret code, the token: we will talk about it in 74.4. The blank line separates the headers from the body. The body is JSON, and you already know how to read that.

<a id="f-l74-01"></a>
**Figure 74.1**

![A program sends the controller an HTTP request with a method, an address, headers, and a body. The controller responds with a status code, headers, and the data in JSON. With a wrong token, it responds with 401; for a resource that does not exist, it responds with 404.](../figure/L74/F-L74-01.svg)

A REST request and its response. Every exchange is complete on its own: the server does not need to remember the previous one.

A **REST API** (*Representational State Transfer*) is an API built with the rules of the web. Three ideas matter to you:

- everything is a **resource** with its own address: the list is `/api/devices`, a single switch is `/api/devices/sw-n01-1`;
- there are only a few actions, the same for every resource: the HTTP **methods**;
- every request is **complete on its own**: it carries the credentials and everything else it needs. The server does not have to remember the previous request.

<a id="q-l74-01"></a>
**Stop and try · Q-L74-01** · *single choice*

In the `curl` response above, what tells you that the content should be read as JSON?

- **A.** The code `200 OK`.
- **B.** The address, which contains `/api/`.
- **C.** The `Server:` line.
- **D.** The header `Content-Type: application/json`.

<details>
<summary>Feedback</summary>

**Correct answer: D.**

- **A.** The code tells you how the request went, not what format the data is in: a web page also arrives with a 200.
- **B.** That is just a name chosen by whoever wrote the API.
- **C.** It tells you which program responded.
- **D.** Correct: `Content-Type` states the format of the body.

</details>

---

<a id="l74_3"></a>
## 74.3 Five verbs and a number

<a id="t-l74-02"></a>
**Table 74.2 · T-L74-02** · the methods

| Method | What it does | Idempotent? | Example |
| --- | --- | --- | --- |
| **GET** | reads, changes nothing | yes | the list of switches |
| **POST** | creates a new resource, or starts an action | **no** | registering a new switch |
| **PUT** | puts the content you send **in place of** what is there | yes | rewriting a switch's whole record |
| **PATCH** | changes **only a part** | not guaranteed | correcting only the description |
| **DELETE** | deletes | yes | removing a switch that is no longer in use |

“Idempotent” matters when the network acts up. You send a request and the response never arrives: was the request carried out or not? With a PUT, you can safely send it again. With a POST, you risk **two** registered switches, or two changes started.

Watch the difference between PUT and PATCH. If you use a PUT to send only `{"description": "till 3"}`, you are saying “this is the **whole** record”: the other fields may disappear.

The first line of the response always contains a three-digit number, the status code (`200` in the example above). Its first digit is enough to tell you where you stand.

<a id="t-l74-03"></a>
**Table 74.3 · T-L74-03** · the status codes

| Family | Meaning | Codes to recognize |
| --- | --- | --- |
| **2xx** | done | `200` OK · `201` created · `204` done, no body |
| **3xx** | the resource is somewhere else | `301`, `302` |
| **4xx** | **you** got the request wrong | `400` malformed request · `401` I don't know who you are · `403` I know who you are, but you can't do this · `404` it does not exist · `429` too many requests |
| **5xx** | the problem is **on the server** | `500` internal error · `503` service unavailable |

Here is the answer to **P-L74-01**: it is **B**. The controller responds `404 Not Found`, often with an explanation in the body. Silence (**A**) and a refused connection (**D**) are a different kind of problem: in those cases, the request never reached an API. Here TCP worked and so did the API: it is the **resource** that is missing. And an “empty but normal” response (**C**) would be dangerous, because it would mix up “it does not exist” with “it exists and has no data”: the code is there to tell them apart.

> **Common mistake · 401 and 403.** The names are misleading: `401 Unauthorized` is about **authentication** (missing or wrong credentials), while `403 Forbidden` is about **authorization** (I recognized you, but you are not allowed to do this). It is the first distinction in [54.2](L54_aaa.md#l54_2). With a 401, you check the token; with a 403, you check the permissions, and a new token does not help.

<a id="q-l74-02"></a>
**Stop and try · Q-L74-02** · *matching*

| Situation | Code |
| --- | --- |
| 1. The token has expired | a. `403` |
| 2. The report's account tries to delete a switch, and it is only allowed to read | b. `503` |
| 3. You have created a resource | c. `401` |
| 4. The controller is restarting | d. `201` |

<details>
<summary>Feedback</summary>

**1–c, 2–a, 3–d, 4–b.** Number 2 is good news: the account has the minimum permissions, and that is what you want for a program that only has to read.

</details>

---

<a id="l74_4"></a>
## 74.4 The token is a password

The controller has to know who is asking. The way to do this varies from product to product; a very common one is the **token**: a long string that the server gives you and that you send back with every request, in the header `Authorization: Bearer …`. *Bearer* means exactly what it says: whoever **bears** (carries) the token gets in. There is no other check. Like a banknote, it works for whoever is holding it.

Four rules follow from this:

1. **HTTPS only**, and the certificate must be **checked**. If your program does not trust the controller's certificate, the solution is to give it the certificate of the internal certificate authority, not to turn off the check. Turning it off means handing the token to anyone who gets in the middle.
2. **Never in the code.** Code ends up in Git, in an email, in a chat with an AI ([63.4](L63_prompt_ai.md#l63_4)). The token stays **outside**: in an **environment variable** (a value that the system passes to the program when it starts) or in a secrets manager.
3. **The minimum permissions.** A **read-only** account just for the report ([53.6](L53_sicurezza_concetti.md#l53_6)).
4. **An expiration date**, and a way to revoke it.

> **In the real world · “I deleted it right away.”** A secret that ends up in a Git commit stays there even if the line is removed in the next commit: the history keeps it ([61.7](L61_gestione_rete.md#l61_7)). The only remedy is to **revoke** the secret and create a new one.

> **Break.** If you need one, stop here. When you come back, answer these: what are the four parts of a request? What is the difference between 401, 403, and 404?

---

<a id="l74_5"></a>
## 74.5 Just enough Python

**Python** is a programming language widely used in network automation: it reads almost like plain text, and it has ready-made libraries for everything. To understand the report program, you need just six ideas.

<a id="t-l74-04"></a>
**Table 74.4 · T-L74-04** · six Python ideas

| Idea | How you write it | What it does |
| --- | --- | --- |
| **Variable** | `approved = "17.12.04"` | gives a name to a value |
| **List and dictionary** | `["a", "b"]` · `{"name": "sw-stor-1"}` | they are the arrays and objects of JSON |
| **Loop** | `for d in devices:` | repeats the indented lines, once for each item |
| **Condition** | `if not d["reachable"]:` | runs the indented lines only if it is true |
| **Function** | `def read_devices():` | a piece of a program with a name, which you can call when you need it |
| **Import** | `import requests` | uses a library written by others |

As in YAML, **indentation matters**: it shows which lines are “inside” a loop or a function.

<a id="es-l74-01"></a>
**Worked example · ES-L74-01** · finding the switches that do not respond

**Question:** from the list `devices`, you want the names of the ones that are not reachable.

In words: take the devices one at a time; if a device is not reachable, add its name to a list. In Python, the translation is almost word for word:

```python
unreachable = []
for d in devices:
    if not d["reachable"]:
        unreachable.append(d["name"])
```

1. `unreachable = []`: an empty list, ready to fill.
2. `for d in devices:`: each time around, `d` is **one** switch, that is, a dictionary.
3. `if not d["reachable"]:`: the JSON `false` has become `False`; `not` reverses it.
4. `append` adds the name to the end of the list.

Python lets you write the same four lines as just one, and that is how you will find it in the program:

```python
unreachable = [d["name"] for d in devices if not d["reachable"]]
```

Read it starting from `for`: “for every `d` in the list that is not reachable, take the name”. The two versions are equivalent: use the one you understand better.

**The reasoning in brief:** first the sentence in plain words, then the code. If you cannot say it in plain words, the problem is not Python.

<a id="q-l74-03"></a>
**Stop and try · Q-L74-03** · *single choice*

You want the list of the names of the switches with software other than `17.12.04`. Which line is right?

- **A.** `[d["version"] for d in devices if d["name"] != "17.12.04"]`
- **B.** `[d["name"] for d in devices if d["version"] == "17.12.04"]`
- **C.** `[d["name"] for d in devices if d["version"] != "17.12.04"]`
- **D.** `[d["name"] for d in devices]`

<details>
<summary>Feedback</summary>

**Correct answer: C.**

- **A.** Name and version are swapped: it compares the name with a version number, so it takes every switch.
- **B.** `==` means “equal to”: this is the list of the ones that are **already** up to date.
- **C.** Correct: `!=` means “not equal to”.
- **D.** No filter: all the names.

</details>

---

<a id="l74_6"></a>
## 74.6 The report program

Here is the whole program. Read it once without stopping, then come back to the explanations.

```python
"""Weekly switch report: reads the controller, changes nothing."""
import os
import sys
from collections import Counter
from datetime import date

import requests

BASE = os.environ.get("CONTROLLER_URL", "http://127.0.0.1:8000")
APPROVED = "17.12.04"

def read_devices():
    token = os.environ["CONTROLLER_TOKEN"]
    response = requests.get(
        f"{BASE}/api/devices",
        headers={"Authorization": f"Bearer {token}", "Accept": "application/json"},
        timeout=10,
    )
    response.raise_for_status()
    data = response.json()
    if len(data["devices"]) != data["total"]:
        raise ValueError("incomplete list")
    return data["devices"]

def write_report(devices):
    versions = Counter(d["version"] for d in devices)
    unreachable = [d["name"] for d in devices if not d["reachable"]]
    to_update = [d["name"] for d in devices if d["version"] != APPROVED]

    lines = [f"SWITCH REPORT - {date.today():%Y-%m-%d}", f"Devices: {len(devices)}"]
    for version, count in versions.most_common():
        lines.append(f"  {version}: {count}")
    lines.append(f"Not reachable: {', '.join(unreachable) or 'none'}")
    lines.append(f"Needs update to {APPROVED}: {', '.join(to_update) or 'none'}")
    return "\n".join(lines)

if __name__ == "__main__":
    try:
        print(write_report(read_devices()))
    except KeyError as error:
        sys.exit(f"ERROR: missing {error} (environment variable or JSON key)")
    except (requests.RequestException, ValueError) as error:
        sys.exit(f"ERROR: report not produced: {error}")
```

**`read_devices`** talks to the controller.

- `os.environ["CONTROLLER_TOKEN"]` takes the token from the environment. There is no secret in the file.
- `requests.get(…)` makes the GET. `requests` is a widely used library for HTTP; `f"…{BASE}…"` inserts the value of a variable into a piece of text.
- `timeout=10`: if nothing arrives for ten seconds, the program gives up. Without this line, `requests` can wait **forever**.
- `raise_for_status()`: if the code is 4xx or 5xx, the program stops here with an error. Without it, the program would read the error message as if it were the list.
- `response.json()` turns the JSON text into lists and dictionaries.
- `len(…)` counts the items, and `raise ValueError(…)` stops everything with an error of our own. `len(data["devices"]) != data["total"]`: the controller states how many devices it knows; have we received the same number? Many APIs respond **in pages**, for example 25 items at a time. A report based on the first page looks perfect, and it is wrong.

**`write_report`** knows nothing about HTTP: it receives a list and returns text. Keeping “asking” separate from “processing” lets you test the second part with made-up data. `Counter` counts how many times each version appears, and `most_common()` lists them starting with the most frequent. `{date.today():%Y-%m-%d}` writes today's date as year-month-day. `', '.join(…)` joins the names with commas; if the list is empty, `or 'none'` puts that word instead. `"\n".join(lines)` joins the lines, each one on a new line.

**At the bottom**, `if __name__ == "__main__":` means “only if the file was launched as a program”. Then come `try` and `except`: “try this; if it goes wrong in this way, do that”. `sys.exit` with a message ends the program and reports an **error** to the system, so whoever launched it, whether a person or a scheduler, can notice.

Here is the answer to **P-L74-02**: it is **D**. A program that runs on its own must **fail loudly**. Silently reusing old data (**A**) produces a false report with today's date, which is worse than no report. “0 devices” (**B**) is another lie: the program did not count zero devices, it was unable to count. Retrying a few times, with a pause in between, makes sense; retrying forever (**C**) means that nobody will ever know it is stuck.

And you would still find out late if nobody read the errors. At 7:00 on Monday, the program is launched by a scheduler, for example **cron** on Linux: `0 7 * * 1` means “minute 0, hour 7, any day of the month, any month, on Mondays”. Decide **in advance** who receives the message if something goes wrong. And remember that cron does **not** see the variables you set in your terminal: you have to pass it the token explicitly, for example from a file that only the report's account can read.

> **Under the hood · Is old data still data?** In the report, `sw-n01-1` is both “not reachable” **and** “needs update”. If it does not respond, how does the controller know its version? It is the last one it saw. Maybe someone has updated the switch on site in the meantime. A good report would say so. The program copies faithfully; understanding what the data means is still your job.

<a id="q-l74-04"></a>
**Stop and try · Q-L74-04** · *multiple choice (more than one correct answer)*

A colleague removes `raise_for_status()` “because it works anyway”. The token expires. The body of the 401 response is `{"error": "missing or wrong token"}`. What happens? Select all the correct answers.

- **A.** `response.json()` works: the error message is valid JSON too.
- **B.** The program stops at the line that looks for the key `"devices"`, which is not there.
- **C.** The controller renews the token by itself.
- **D.** The message will mention a missing key, and whoever reads it will look for the fault in the wrong place.
- **E.** The report comes out right: the status code is only informational.

<details>
<summary>Feedback</summary>

**Correct answers: A, B, D.**

- **A.** Correct: the body is perfectly good JSON, but it is not what you expected.
- **B.** Correct: it is a `KeyError`.
- **C.** The server does not renew anything on its own initiative.
- **D.** Correct: “missing 'devices'” sends people looking for a change in the API, while the problem is the token. Checking the code **right away** gives the real error.
- **E.** The status code is the first thing to look at.

</details>

---

<a id="l74_7"></a>
## 74.7 Lab: a fake controller, a real program

You do not have a controller at home, and you do not need one. A second Python program, below, pretends to be one: it listens on **your** computer, knows 20 switches, checks the token, and responds with the right codes. Every result shown under “What to expect” was actually produced by running the programs.

Save it as `fake_controller.py`:

```python
"""Fake controller: a miniature REST API, only for the lab."""
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

TOKEN = "Example-Token-Lab-1"  # fake: in a real program the secret is not in the code
FIELDS = {"name", "ip", "version", "reachable"}
NEW, OLD = "17.12.04", "17.09.05"
TO_UPDATE = ("sw-stor-2", "sw-n01-1", "sw-n04-1", "sw-n04-2", "sw-n04-3")
DOWN = ("sw-n01-1",)

devices = {}
for zone, count in [("stor", 5), ("n01", 3), ("n02", 3), ("n03", 3), ("n04", 3), ("n05", 3)]:
    net = 0 if zone == "stor" else int(zone[1:])
    for n in range(1, count + 1):
        name = f"sw-{zone}-{n}"
        devices[name] = {
            "name": name,
            "ip": f"10.20.{net}.{10 + n}",
            "version": OLD if name in TO_UPDATE else NEW,
            "reachable": name not in DOWN,
        }

class Api(BaseHTTPRequestHandler):
    def reply(self, code, data=None, allowed=None):
        body = b"" if data is None else json.dumps(data, indent=2).encode()
        self.send_response(code)
        if body:
            self.send_header("Content-Type", "application/json")
        if allowed:
            self.send_header("Allow", allowed)
        if code != 204:
            self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def resource(self):
        """Checks the token; returns the requested name, "" for the list, None if it has already replied."""
        if self.headers.get("Authorization") != f"Bearer {TOKEN}":
            return self.reply(401, {"error": "missing or wrong token"})
        parts = self.path.strip("/").split("/")
        if parts[:2] != ["api", "devices"] or len(parts) > 3:
            return self.reply(404, {"error": "no such resource"})
        name = parts[2] if len(parts) == 3 else ""
        if name and name not in devices:
            return self.reply(404, {"error": f"{name}: unknown device"})
        return name

    def do_GET(self):
        name = self.resource()
        if name:
            self.reply(200, devices[name])
        elif name == "":
            self.reply(200, {"net": "Valli Supermarkets", "total": len(devices),
                             "devices": list(devices.values())})

    def do_POST(self):
        name = self.resource()
        if name is None:
            return
        if name:
            return self.reply(405, {"error": "use POST on the list"}, "GET, DELETE")
        try:
            new = json.loads(self.rfile.read(int(self.headers.get("Content-Length", 0))))
        except ValueError:
            new = None
        if not isinstance(new, dict) or set(new) != FIELDS or not isinstance(new["name"], str):
            return self.reply(400, {"error": "name, ip, version, reachable are required"})
        name = new["name"]
        if name in devices:
            return self.reply(409, {"error": f"{name}: already exists"})
        devices[name] = new
        self.reply(201, new)

    def do_DELETE(self):
        name = self.resource()
        if name:
            del devices[name]
            self.reply(204)
        elif name == "":
            self.reply(405, {"error": "delete one device at a time"}, "GET, POST")

if __name__ == "__main__":
    print("Fake controller on http://127.0.0.1:8000 (Ctrl+C to stop it)")
    HTTPServer(("127.0.0.1", 8000), Api).serve_forever()
```

You do not have to understand all of it. But do recognize `do_GET`, `do_POST`, and `do_DELETE`, one for each method, and the codes 200, 201, 204, 400, 401, 404, 405 (*method not allowed*: that method cannot be used on that resource), and 409 (*conflict*: it already exists). It listens only on `127.0.0.1`, that is, only for this computer, and it uses HTTP **without** encryption: that is fine only because the data never leaves the machine.

<a id="a-l74-01"></a>
**Activity · A-L74-01** · from a request by hand to the report

**Preparation** (Linux; on Ubuntu or Debian you may first need `sudo apt install python3-venv curl`). A **virtual environment** keeps this project's libraries separate from everything else:

```
user@labvm:~$ mkdir report && cd report
user@labvm:~/report$ python3 -m venv ve
user@labvm:~/report$ . ve/bin/activate
(ve) user@labvm:~/report$ pip install requests
```

Save the two programs in the folder. (On Windows, in PowerShell, you activate the environment with `ve\Scripts\Activate.ps1` and set the variable with `$env:CONTROLLER_TOKEN = "…"`. The `curl` commands in steps 5–7 are written for Linux: in PowerShell, quotes and backslashes work differently.)

1. In a **first** terminal: `python fake_controller.py`. Leave it open.
2. In a **second** terminal, go back to the folder and activate the environment again (`cd ~/report`, then `. ve/bin/activate`: it applies to one terminal at a time). Run `python report.py` **without** setting the token. What does it say?
3. Type `export CONTROLLER_TOKEN=wrong` and try again.
4. Type `export CONTROLLER_TOKEN=Example-Token-Lab-1` (it is the fake controller's token, and it works only here) and try again.
5. Make three requests by hand with `curl -i -H "Authorization: Bearer $CONTROLLER_TOKEN"`: the list, the switch `sw-n04-2`, and the switch `sw-n99-1`. Write down the codes.
6. Create a switch, then run the report again:

```
curl -i -X POST -H "Authorization: Bearer $CONTROLLER_TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"sw-test-1","ip":"10.20.9.11","version":"17.12.04","reachable":true}' \
  http://127.0.0.1:8000/api/devices
```

7. Repeat **the same** POST. Then delete the switch with `-X DELETE` at the address `…/api/devices/sw-test-1`, twice.
8. Stop the controller with Ctrl+C and run the report.

<details>
<summary>What to expect</summary>

- **Step 2:** `ERROR: missing 'CONTROLLER_TOKEN' (environment variable or JSON key)`.
- **Step 3:** `ERROR: report not produced: 401 Client Error: Unauthorized for url: http://127.0.0.1:8000/api/devices`.
- **Step 4:** the report, with today's date:

```
SWITCH REPORT - 2026-12-23
Devices: 20
  17.12.04: 15
  17.09.05: 5
Not reachable: sw-n01-1
Needs update to 17.12.04: sw-stor-2, sw-n01-1, sw-n04-1, sw-n04-2, sw-n04-3
```

- **Step 5:** 200, 200, 404. In the first terminal, one line appears for each request, with its code: these are the server's logs.
- **Step 6:** `201 Created`; the report now counts 21 devices, 16 of them with 17.12.04.
- **Step 7:** the second POST receives a **409**: this server notices the duplicate; others would create two entries. The first DELETE receives `204 No Content`, the second a 404. DELETE is idempotent all the same: what counts is the **final state**, and after one attempt or two, the switch is not there. The response can change.
- **Step 8:** a long message that starts with `ERROR: report not produced: HTTPConnectionPool(host='127.0.0.1', port=8000)` and contains `Failed to establish a new connection`. This is the case from P-L74-02: no report, and the reason in writing. The exact wording of the rest depends on the system.

</details>

<a id="a-l74-02"></a>
**Activity · A-L74-02** · a variation without instructions: the report by zone

The customer asks for one more line for each zone (`stor`, `n01`…): how many switches are **to be updated**, out of how many. Change only `write_report`. The name is always `sw-ZONE-NUMBER`, and `name.split("-")` splits it into a list of three pieces.

<details>
<summary>What to expect</summary>

One possible solution, to insert before `return`:

```python
    for zone in sorted({d["name"].split("-")[1] for d in devices}):
        group = [d for d in devices if d["name"].split("-")[1] == zone]
        old = [d for d in group if d["version"] != APPROVED]
        lines.append(f"  {zone}: {len(old)} of {len(group)}")
```

The curly braces create a **set**, where each zone appears only once. The result:

```
  n01: 1 of 3
  n02: 0 of 3
  n03: 0 of 3
  n04: 3 of 3
  n05: 0 of 3
  stor: 1 of 5
```

Check: the first numbers add up to 5, the second ones to 20. Store 4 jumps out at you: the whole store has been left behind, probably because an update was never done. In the list of names, this was much harder to see.

</details>

If you want to try a real API, Cisco offers free environments called **DevNet Sandbox**, which require registration. Availability changes over time: check the official site to see what is available.

---

<a id="l74_8"></a>
## 74.8 Talking directly to the devices: NETCONF and RESTCONF

The controller has an API, but not every network has a controller. What about the device itself? Until now, a program that talked to a switch pretended to be a person: SSH, `show version`, and then searching for words in the text. If a new version moves just one column, the program reads nonsense.

The idea is the same as today's: **structured data** instead of text made for human eyes. You need two things.

**YANG** is the language used to write the **models**: which data exists, what it is called, what type it is, which values it allows. Some models are shared by several vendors, for example `ietf-interfaces`, and others belong to a single vendor. YANG is the **schema**, not a protocol; the data travels in XML or JSON.

Then you need a protocol to read and write the data.

<a id="t-l74-05"></a>
**Table 74.5 · T-L74-05** · two protocols, the same models

| | **NETCONF** (RFC 6241) | **RESTCONF** (RFC 8040) |
| --- | --- | --- |
| Transport | SSH, TCP port **830** | HTTPS, TCP port 443 |
| Format | XML | XML or JSON |
| Operations | `get-config`, `edit-config`, `commit`… | GET, POST, PUT, PATCH, DELETE |
| Strong point | can offer a **candidate** configuration, to validate and apply all at once | simple, like any REST API |
| Enabled on IOS XE with | `netconf-yang` | `restconf` and `ip http secure-server` |

With RESTCONF, a question to one of the Valli switches would look like this (a **reconstructed** example, not actually run):

```
user@labvm:~$ BASE=https://sw-n01-2.valli.example/restconf/data
user@labvm:~$ curl --cacert ca-valli.pem -u report \
  -H "Accept: application/yang-data+json" \
  "$BASE/ietf-interfaces:interfaces/interface=GigabitEthernet1%2F0%2F1"
Enter host password for user 'report':
{
  "ietf-interfaces:interface": {
    "name": "GigabitEthernet1/0/1",
    "description": "TILL 1",
    "type": "iana-if-type:ethernetCsmacd",
    "enabled": true
  }
}
```

The first line puts the beginning of the address in `BASE`, just to make the command shorter. The rest follows the model: `ietf-interfaces` is the YANG module, `interfaces` the container, `interface=…` the entry in the list. `%2F` is the slash `/`, written so that it does not look like a separator in the address. `--cacert` points to the certificate of the customer's internal certificate authority: the check stays **on**.

And the user `report`? On IOS XE, unless you configure something else, only a user with privilege level 15, that is, an administrator, can get in. To give an account like `report` read-only access, you add specific access rules (**NACM**, *NETCONF Access Control Model*, which also applies to RESTCONF). In any case, it is a good idea to limit **where** that port can be reached from as well ([ES-L73-01](L73_sicurezza_avanzata.md#es-l73-01)).

**What about Ansible?** It is not a competitor. For bringing many devices to a known state, Ansible already has everything: inventory, idempotency, recap. For collecting data, cross-checking it, and producing something custom-made, a Python program is more convenient. If after a hundred lines of Python you realize that you have rewritten Ansible, go back to Ansible.

<a id="cg-l74-01"></a>
**Guided case · CG-L74-01** · adding a description

You want to change **only** the description of `GigabitEthernet1/0/1` on `sw-n01-2` with RESTCONF. Fill in the blanks.

1. The right method is **____**, because it changes only a part; with **____** you risk rewriting the whole interface.
2. In the request, the header that states the format of what you **send** is **____**; the one that says what you want to **receive** is `Accept`.
3. If all goes well and there is nothing to return, the code is **____**.
4. The change is now in the running configuration. Will it still be there after a reload? **____**.

<details>
<summary>Feedback</summary>

1. **PATCH**; with **PUT**, whatever you do not send may disappear.
2. **`Content-Type`** (here `application/yang-data+json`).
3. **`204 No Content`**.
4. **Not necessarily**: it depends on the device. Some update the startup configuration by themselves; on others, saving is a separate operation. Check the startup configuration and, if the change is not there, **save it** ([48.2 in L48](L48_configurazioni_software.md#l48_2)).

</details>

<a id="ct-l74-01"></a>
**Your turn · CT-L74-01** · the program at the Serra warehouse

*(Invented case.)* The Serra company has a 30-line program that every night reads the list of access points from a controller and uses a POST to turn off the ones with no clients. One morning, **all** the access points turn out to be off. Reading the code, you find: the token written in the file, with administrator permissions; no `timeout`; no check of the status code; and if the list of clients is missing, the program treats it as empty.

1. Work out what may have happened.
2. Propose four corrections, in order of importance.
3. Which test would have revealed the problem earlier?

<details>
<summary>Solution</summary>

1. One explanation that fits the clues: that night, the request for the clients received an error (a token missing a permission, a service restarting…). The program did not look at the code, found no list, read that as “no clients”, and turned everything off. “I don't know” became “zero”.
2. First of all: check the status code and **stop** if data is missing. Then a safety limit: if the program is about to turn off more than a few access points, it should not do it, and it should raise an alert. Then a dedicated account with only the permissions it needs, and the token **revoked** and moved out of the file. Finally, a `timeout` and a log of what the program has done.
3. A test **with the fault**: a fake controller that responds with 503, or a wrong token. Testing only the case where everything works tells you nothing about what happens at three in the morning.

</details>

---

<a id="l74_9"></a>
## 74.9 Explain it in your own words

<a id="e-l74-01"></a>
**Explain it in your own words · E-L74-01** · *open answer*

Marta asks you: “Why doesn't the technician have the controller send the report, instead of writing a program? And what if the program gets it wrong?” Answer in 6–8 lines. Use: request, response, error, read-only.

<details>
<summary>Criteria and sample answer</summary>

**A good answer:**

- admits that, if the controller already produces that report, it is better to use it;
- explains the program as a **request** and a **response**, plus the copying work;
- says that the program stops and reports the **error** instead of making something up;
- says that the access is **read-only**: in the worst case the report is missing, but the network is not touched.

**Example:** “If the controller already had that report, we would use it: one less program to look after. But the customer wants it done their way. The program sends a request to the controller, receives the response with the twenty switches, and does what the technician used to do by hand: it counts and compares. Can it be wrong? Yes, if we wrote it badly; that is why, the first time, we compared its report with the one made by hand. And if the controller does not respond, the program does not make anything up: it writes the error and stops. Its access is read-only, so the worst that can happen is a Monday without a report.”

</details>

---

<a id="l74_r2"></a>
## Summary

- **Request:** method, address, headers, body. **Response:** code, headers, body.
- **REST:** every resource has an address, there are only a few methods, the same for all of them, and every request is complete on its own.
- **GET** reads, **POST** creates (not idempotent), **PUT** replaces, **PATCH** changes a part, **DELETE** deletes.
- **2xx** done, **4xx** wrong request, **5xx** server problem. `401` who are you?, `403` you can't, `404` it's not there.
- The **token** is a password: HTTPS with the certificate checked, outside the code, few permissions, an expiration date.
- In a program that runs on its own: a `timeout`, a check of the code, a complete list, a **loud** error. “I don't know” is not “zero”.
- **YANG** describes the data; **NETCONF** (SSH, 830, XML) and **RESTCONF** (HTTPS, JSON or XML) carry it.

---

<a id="l74_v"></a>
## 74.10 Lesson quiz

Ten questions; the last four review L62, L61, L22, and L54. Write down how sure you are, then check your answers in section 74.11.

<a id="v-l74-01"></a>
### V-L74-01 · single choice

Which method do you use to read the list of VLANs, knowing that it must not change anything?

- **A.** POST
- **B.** GET
- **C.** PUT
- **D.** PATCH

<a id="v-l74-02"></a>
### V-L74-02 · read an output

```
HTTP/1.1 403 Forbidden
Content-Type: application/json

{"error": "user report is not allowed to change devices"}
```

Is the token valid? Did the request reach the server? Does renewing the token solve the problem?

<a id="v-l74-03"></a>
### V-L74-03 · single choice

After a POST that creates a switch, the connection drops before the response arrives. What is the best thing to do?

- **A.** Repeat the POST right away: it is idempotent.
- **B.** Assume it succeeded.
- **C.** Delete all the recent switches.
- **D.** Check with a GET whether the switch exists, then decide.

<a id="v-l74-04"></a>
### V-L74-04 · find the mistake

Find at least three problems.

```python
import requests
response = requests.get("https://controller.valli.example/api/devices",
                        headers={"Authorization": "Bearer Example-Token-Lab-1"},
                        verify=False)
print(len(response.json()["devices"]), "switches, all good")
```

<a id="v-l74-05"></a>
### V-L74-05 · put in order

Put the things that `report.py` does in order.

- **A.** It turns the JSON into lists and dictionaries.
- **B.** It counts the versions and writes the lines.
- **C.** It takes the token from the environment.
- **D.** It checks the status code.
- **E.** It sends the GET.

<a id="v-l74-06"></a>
### V-L74-06 · open answer

Why compare `total` with the number of items received? Give an example of a wrong report that this check prevents.

<a id="v-l74-07"></a>
### V-L74-07 · review L62 · single choice

In Ansible, a task that has already been run reports `ok` and not `changed` the second time. Which HTTP method does this behavior resemble most, if you repeat the request with the same data?

- **A.** PUT
- **B.** POST
- **C.** none: HTTP has no idempotency
- **D.** all of them equally

<a id="v-l74-08"></a>
### V-L74-08 · review L61 · single choice

The Valli controller goes down. What happens to the tills in the stores, which talk to the server through the switches?

- **A.** They stop: without a controller, the switches do not forward.
- **B.** Only the ones with the new software work.
- **C.** They keep working: the data plane is in the switches.
- **D.** They keep working, but the automatic report replaces them.

<a id="v-l74-09"></a>
### V-L74-09 · review L22 · single choice

`Failed to establish a new connection`, with an immediate refusal. What has most likely happened?

- **A.** The token is wrong.
- **B.** The host replied, but no program is listening on that TCP port.
- **C.** The resource does not exist.
- **D.** The JSON is not valid.

<a id="v-l74-10"></a>
### V-L74-10 · review L54 · short answer

State which status codes correspond to a failure of the first A and of the second A of AAA. What about the third A: which part of it does `report.py` not do?

---

<a id="l74_s"></a>
## 74.11 Explained solutions

<a id="s-v-l74-01"></a>
### Solution V-L74-01

**Correct answer: B.**

- **A.** POST creates or starts something.
- **B.** Correct: GET reads.
- **C.** PUT replaces the content.
- **D.** PATCH changes part of it.

Reread [74.3](#l74_3).

<a id="s-v-l74-02"></a>
### Solution V-L74-02

The server responded, so the request arrived. The token is valid: the server **knows** that you are `report`. Renewing it changes nothing, because the new one would have the same permissions. Either the request is wrong (why is a report **changing** something?) or you need a different account. Reread [74.3](#l74_3).

<a id="s-v-l74-03"></a>
### Solution V-L74-03

**Correct answer: D.**

- **A.** POST is **not** idempotent: you risk a duplicate.
- **B.** The request may never have arrived.
- **C.** You would delete good entries too.
- **D.** Correct: GET changes nothing and removes the doubt.

Reread [74.3](#l74_3).

<a id="s-v-l74-04"></a>
### Solution V-L74-04

1. The **token in the code**. 2. **`verify=False`**: the certificate is not checked, and the token can end up with whoever gets in the middle. 3. No **`timeout`**. 4. No check of the **status code**. 5. No comparison with `total`. 6. Nothing tells us that it is “all good”: the program has only **counted**. Reread [74.4](#l74_4) and [74.6](#l74_6).

<a id="s-v-l74-05"></a>
### Solution V-L74-05

**Correct order: C, E, D, A, B.**

The status code is checked **before** the body is read. Reread [74.6](#l74_6).

<a id="s-v-l74-06"></a>
### Solution V-L74-06

Because many APIs respond in pages: without noticing, you may read only the first one. Example: 20 switches, pages of 10. The report says “Devices: 10” and lists only `sw-stor-2` and `sw-n01-1` as needing an update; the three old switches in store 4 were on the second page, and nobody updates them. The check stops the program instead of letting half a list pass as complete. Reread [74.6](#l74_6).

<a id="s-v-l74-07"></a>
### Solution V-L74-07

**Correct answer: A.**

- **A.** Correct: sending the same PUT again leaves the resource in the same state.
- **B.** A repeated POST can create two resources.
- **C.** Idempotency is a property that is also defined for HTTP methods.
- **D.** POST is not idempotent, and PATCH does not guarantee it.

Reread [62.8 in L62](L62_ansible.md#l62_8).

<a id="s-v-l74-08"></a>
### Solution V-L74-08

**Correct answer: C.**

- **A.** User traffic does not go through the controller.
- **B.** The version has nothing to do with it.
- **C.** Correct: you lose centralized management, not forwarding.
- **D.** A report does not carry packets.

Reread [61.4 in L61](L61_gestione_rete.md#l61_4).

<a id="s-v-l74-09"></a>
### Solution V-L74-09

**Correct answer: B.**

- **A.** With a wrong token, the connection opens and a 401 arrives.
- **B.** Correct: the SYN gets an RST back right away. If nothing came back instead, the program would wait until the `timeout`: a filter, or a host that is turned off.
- **C.** That would be a 404: again, a response.
- **D.** The JSON is read much later.

Reread [22.4 in L22](L22_tcp_udp.md#l22_4).

<a id="s-v-l74-10"></a>
### Solution V-L74-10

**Authentication** failed: `401`. **Authorization** failed: `403`. The third is **accounting**: the record of who asked for what and when. `report.py` does not write it; the server keeps it, in its logs. This is one reason to give the report **its own** account: the record then shows whether a request came from the report or from you. Reread [54.2 in L54](L54_aaa.md#l54_2).

---

<a id="l74_k"></a>
## 74.12 Review cards

| ID | Question | Answer |
| --- | --- | --- |
| K-L74-01 | The four parts of an HTTP request? | Method, address, headers, body |
| K-L74-02 | PUT or PATCH? | PUT replaces everything; PATCH changes a part |
| K-L74-03 | Which common method is not idempotent? | POST: repeating it can create two resources |
| K-L74-04 | 401, 403, 404? | I don't know who you are; you can't; it does not exist |
| K-L74-05 | 4xx and 5xx? | The request is wrong; the server has a problem |
| K-L74-06 | Where does the token go? | Outside the code: an environment variable or a secrets manager |
| K-L74-07 | Three protections in a program that queries an API? | A `timeout`, a check of the status code, a check that the list is complete |
| K-L74-08 | What is YANG? | The language that describes the data models, not a protocol |
| K-L74-09 | NETCONF and RESTCONF: transport and format? | SSH 830, XML; HTTPS, JSON or XML |

---

<a id="l74_f"></a>
## Lesson sources

- R. Fielding et al., *HTTP Semantics*, RFC 9110, 2022 (methods, idempotency, status codes); L. Dusseault, J. Snell, *PATCH Method for HTTP*, RFC 5789, 2010.
- M. Jones, D. Hardt, *Bearer Token Usage*, RFC 6750, 2012.
- R. Enns et al., *NETCONF*, RFC 6241, 2011; M. Bjorklund, *YANG 1.1*, RFC 7950, 2016; A. Bierman et al., *RESTCONF Protocol*, RFC 8040, 2017.
- Cisco, *Programmability Configuration Guide, IOS XE 17.12*, “RESTCONF Protocol” (how to enable it, user with privilege level 15, codes 200, 201, and 204) (consulted in summary on December 20, 2026).
- Cisco, *Programmability Configuration Guide, IOS XE 17.17.x*, “Model Based AAA” (initial access for privilege level 15 only, NACM rules for other users): <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/1717/b_1717_programmability_cg/m_1717_prog_model_based_aaa.html>.
- Documentation of Python (`http.server`, `os.environ`, `collections.Counter`) and of the Requests library (`timeout`, `raise_for_status`, `verify`) (Python 3.15.3, Requests 2.34.2).
- Cisco, *Configure NETCONF/YANG for Cisco IOS XE 16.X Platforms* (saving to the startup configuration is a separate operation): <https://www.cisco.com/c/en/us/support/docs/storage-networking/management/200933-YANG-NETCONF-Configuration-Validation.html>.
- Cisco, *DevNet Sandbox FAQs* (free environments, a Cisco.com account is required): <https://developer.cisco.com/docs/sandbox/faqs/>. Check availability on the site.

The programs in 74.6 and 74.7 were run on December 23, 2026, on Windows, with Python 3.12.10 and Requests 2.32.3 (the copy included with pip): the outputs in 74.2 and 74.7 come from that run, while the command lines are shown as on Linux. The Italian edition's versions of the same programs were run on December 20 and 22, 2026, with Requests 2.34.2. The RESTCONF example in 74.8 is reconstructed. Valli Supermarkets, the Serra company, the token, and the API `/api/devices` are invented: a real controller uses other addresses, described in its documentation.

---

[← Lesson 73 · Security beyond ACLs](L73_sicurezza_avanzata.md) · [Contents](../README.md#contents) · [Lesson 75 · Observing the network →](L75_osservare.md)
