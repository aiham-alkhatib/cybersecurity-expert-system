# cybersecurity-expert-system

A rule-based expert system that asks an organisation yes/no questions about its assets (network, building, data) and its budget, and answers with a list of recommended security measures. It is written in Python with [experta](https://github.com/nilp0inter/experta), a forward-chaining rule engine in the style of CLIPS.

University project from my informatics engineering studies, uploaded in January 2024. The slides we presented are in `SecurityExpertSystem.pptx`.

## How it works

The whole system is one `KnowledgeEngine` subclass, `Security`, in `ExpertFinal.ipynb`.

- Every answer the user types is declared as a **fact** (for example `Fact(server='y')`).
- Each **rule** fires when the facts it needs are present. A rule either asks the next question (declares a new fact from `input()`) or writes a recommendation.
- Recommendations are appended to `Security.txt` and printed at the end.

There are about 60 rules in two paths:

**Low budget** (the path drawn in the flow chart): asks whether high-level security, valuable data, a network and a server room are needed, and recommends a fixed baseline (guard, cameras and intrusion alarm at the door, secure Wi-Fi), plus cloud backup, antivirus and automatic updates for valuable data, a firewall and VPN for a network, and a windowless, access-restricted server room.

![Flow chart of the low-budget path](flow%20chart.png)

**High budget**: the user picks one or more areas (`d`, `n`, `b`):

- **Network**: server and server room or locked cabinet, firewall and its quality, VPN and its quality; warns when there is neither a firewall nor a VPN.
- **Building**: security team sized by the number of buildings, employee protection, storehouse cameras, security, weapons and bag checkpoints, fire protection, intrusion detection, outdoor cameras and barriers, garage protection, deposit-box room, customer entry registration, cargo tracking.
- **Data**: antivirus budget, employee training, a data protection policy, dedicated security staff.

## Example run (from the saved notebook output)

High budget, areas `db` (data and building), answering `y` to everything:

```
Do you want high budget security?(y,n) y
What type of security do you want(Data,Network,Building)?(d,n,b) db
Do you want high budget antivirus?(y/n) y
Do you need employee training?(y/n) y
...
Do you have one building or multiple buildings?(o,m)m
...

Data Security:
Add high budget antivirus
Hire Employees specialized in CyberSecurity
Initialize a data protection policy in your company
Enroll your employees in data security training program

Building Security :
Add huge number of security guards(10+).
Add GPS tracking system for employees.
Add security checkpoint.
...
Install CCTV cameras at the storehouse.
```

## How to run it

1. Open `ExpertFinal.ipynb` in Jupyter or Google Colab (it was written and run in Colab).
2. The first cell runs `pip install experta`. experta pins old versions of its dependencies (`frozendict==1.2`, `schema==0.6.7`), so it may not install on a recent Python; a separate virtual environment or Colab is the easy way.
3. Run all cells and answer the questions in the last cell with `y` or `n` (or the letters shown in brackets).

## Limits

- The advice is a fixed checklist written by students, not a risk assessment, and it is not based on a standard such as ISO 27001 or the BSI IT-Grundschutz.
- Answers must match exactly; anything other than the expected letters silently ends that branch.
- Recommendations are printed in the order the rules fire, not grouped by topic, and the questions use `input()`, so the engine cannot run without a person typing.
- Two building rules are defined twice in the class (the second definition replaces the first), and the logic, the I/O and the knowledge base all live in one notebook cell.

## What I would do differently today

- Move the rules into a Python module, keep the questions and recommendations as data, and test each path with scripted answers.
- Map the recommendations to a recognised control catalogue so every answer can say which control it comes from and why.
