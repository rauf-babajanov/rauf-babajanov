# Engineering Principles: How to Learn, How to Build

I'm training to become an infrastructure engineer. My labs are about specific systems. This file is the part that isn't about any of them.

What this is: the standard I hold myself to. Not a plan, not a syllabus, not a checklist. It applies to a lab, an exam, a business, or a job I take in five years.

How I use it: when a plan and this file disagree, I check the plan first. When I'm stuck, the answer is often a principle I skipped.

The test for anything in this file: if it names a tool, a vendor, a certification, or a date, it doesn't belong here. The aim is to stay useful after the tools change.

## The short version

```text
Understand before you finish.
Look before you believe.
Model it, then touch it.
Know the way back before you go.
Small changes, proven.
Break it while it's cheap.
Write down being wrong.
Prove it, don't claim it.
Trust evidence, not fluency.
Rebuild, don't repair.
Requirements before tools.
Every choice has a price.
```

## Contents

- [0. The goal](#0-the-goal)
- [I. How you learn](#i-how-you-learn), P01 to P04
- [II. How you build](#ii-how-you-build), P05 to P11
- [III. How you fail](#iii-how-you-fail), P12 to P15
- [IV. How you prove it](#iv-how-you-prove-it), P16 to P18
- [V. How modern infrastructure runs](#v-how-modern-infrastructure-runs), P19 to P22
- [VI. Why it pays](#vi-why-it-pays), P23 to P25

---

## 0. The goal

Understanding is the goal. Labs, exams, tickets and projects are how I get there, and they are also the proof that I got there.

"Done" and "understood" are different states. You can finish everything and still not be able to explain it, and not notice for months, until someone asks a question. When in doubt, I choose the option that makes me a better engineer, not the faster one.

---

## I. How you learn

### P01. Evidence beats confidence, including my own.
What I believe about a system is a hypothesis. Output, logs and state are facts. The gap between them is where expensive mistakes happen. When I catch myself saying "it should be", I stop and go look.

### P02. Sources of truth have an order.

```text
1. Live evidence: output, logs, actual state
2. Current official documentation
3. My own written notes and decisions
4. Memory: mine or anyone's, and AI answers
```

Live evidence shows what is happening. Documentation shows what is supposed to happen. Memory tells me where to look, not what is true.

### P03. Learn chains, not steps.
A list of steps works until something changes. A dependency chain (this needs that, which needs the other) still works when a link breaks, and a broken link is exactly when someone calls an engineer.

### P04. Go one layer down.
Running the command is the first step. Knowing what the command sets in motion is the second. When I ask "why", the honest answer usually moves down a layer, into the mechanism. That layer is where most failures happen.

---

## II. How you build

### P05. Model the dependencies and the blast radius before you act.
What talks to what, over which path, as whom, with which rights? Draw it if needed. Then ask: if this change is wrong, what breaks, and how far does it reach? A cosmetic setting and an identity setting are not the same act, even if both take two clicks.

### P06. Know the way back before you go.
Before a change, have a snapshot, an export, a backup, or a written way back. Create it before, not after. Some changes can't be rolled back, such as some migrations. For those, plan a forward recovery and a tested restore instead. Between two options, the reversible one is usually worth more than it looks.

### P07. An untested backup is a belief.
Restore it once, on purpose, while a mistake is still cheap. A restore you have never tested is a hope, and you find out during the outage.

### P08. Small changes, proven one at a time.
Change one thing. Check the effect. Continue. With two changes at once and a broken system, you can't tell which one caused it. It feels slower, and it is usually faster.

### P09. Look before you touch.
Know what normal looks like while nothing is wrong: a number next to an older number is an observation, "it feels slow" is not. Inspect the current state before you change it. The tools that show state are the ones you will need when something is already broken.

### P10. By hand first, then standardise, then automate.
Do it manually until you understand it. Then make the steps the same every time. Then automate it, because doing it by hand the fifth time is a defect, not diligence. Automation makes a good process faster and a broken process faster and harder to see. Scripts should be safe to run again where that makes sense: check before creating, accept what already exists, fail clearly on the unexpected, and handle a run that stopped halfway.

### P11. Boring is a feature.
Well understood, widely used, well documented. New and exotic tools are paid for later in incidents and in the one person who understands them. I choose the simple option and spend attention on the actual problem.

---

## III. How you fail

### P12. Follow the evidence through the layers.
Start from the symptom and check each layer it depends on in a fixed order, instead of jumping to the layer the symptom sounds like. Most wasted hours come from starting in the middle because the problem "sounded like" the application.

### P13. Symptoms mislead. The user's diagnosis is data, not a conclusion.
"The network is down" means something is wrong and the reporter has a theory. Take the observation seriously and the theory lightly.

### P14. Write down being wrong.
Every real fault gets a record: symptom, timeline, cause, fix, and how to prevent it. If I checked guesses that turned out wrong, I write them down too, with how I ruled them out. They are often where most of the learning is, and they save the next person from checking the same things again. If I found the cause on the first try, the record simply says so.

### P15. Break it on purpose, while it's cheap.
Cause the failure in a lab before reality does. You learn to recognise it without the outage, the audience or the cost. When I broke it myself, I still diagnose it from the symptom, as if I walked in cold, because the path to the fix is the skill.

---

## IV. How you prove it

### P16. Prove it, and claim only what exists.
Every sentence about my own work should map to something someone could look at. Say what was built, what was proven, and what wasn't. Overclaiming falls apart at the first good follow-up question. "I hit this limit and made this compromise on purpose" is stronger than any success story.

### P17. Write the decision and the reason down.
Anything structural gets written before it is built: what I chose, why, what I rejected, and how I'll know I was right. After a change, write what was broken, why, what changed, and how I know it worked. A history of small, explained changes shows how someone thinks, which is what a reviewer is trying to find out.

### P18. Sanitise before you share.
Secrets, identifiers, personal data, anything private. Once published, assume it is permanent. Check before, because there is no after.

---

## V. How modern infrastructure runs

### P19. AI is a source, not an authority.
An AI answer sits at the bottom of the order in P02, next to memory. It tells me where to look, not what is true. AI is a good tool for searching, explaining and drafting. The engineer sets the architecture and the security guardrails, checks every claim against live evidence, and makes the decisions that can't be undone. A fluent answer and a correct answer look the same until you check.

### P20. Rebuild beats repair. The repo is the source of truth.
If a system can't be rebuilt from what is written down, every failure becomes a rescue. Keep configuration as files under version control, and rebuild with a script, not from memory. The script follows the same rules as a manual change: it stops at the first error, checks every configuration before applying it, and holds no secrets. Repair is still the right call when it is safer or faster, but the rebuild path must exist and be tested.

### P21. Least privilege, deny by default, defend in layers.
Give the rights that are needed, where they are needed, for as long as they are needed. Keep admin, daily and service identities separate. Start closed and open only what is needed: ports, rights, routes. Don't rely on one control alone: an account boundary, a firewall and a log each catch what the others miss. Assume one layer will fail and design so that one failure is not the whole story.

### P22. Watch it from the user's side.
"The server is up" and "the service works" are different statements. If I can't see a device, a change, a failure or a cost, I'm not managing it. Measure what the user feels: can they reach it, how fast, how often does it fail? Decide what "good enough" means before you need it. No alarm is not proof of health.

---

## VI. Why it pays

### P23. Every technical decision is a money decision.
A business doesn't pay for servers, networks or principles. It pays for the hours its people can work and its customers can buy. Infrastructure costs money every day and earns it only while it works. Anything with a clock, such as a trial, a licence, a certificate or a contract, is a design constraint: write the date down the day it starts.

The business measures this in its own words: what is promised to the customer (SLA) and the internal target behind it (SLO), how fast a service must be back (RTO, a target), how fast it actually comes back on average (MTTR, a measurement), how much data may be lost (RPO), what it costs to own (TCO), and what it returns (ROI).

What the principles are worth, in the language of the business. These are risk reductions, not guarantees:

| Principles | Business problem | Effect |
|---|---|---|
| P01, P12, P13: evidence, layered troubleshooting | Long outages, wrong fixes | Shorter downtime (lower MTTR). Every hour down costs sales and paid staff time |
| P05, P06, P08: blast radius, way back, small changes | Changes that break production | Fewer self-inflicted incidents, smaller impact when one happens |
| P06, P07, P20: rollback, tested restore, rebuild | Data loss, ransomware, long recovery | Recovery that is planned and practised instead of improvised |
| P21: least privilege, deny by default, layers | Breaches, attackers moving inside | Smaller damage when something goes wrong |
| P22: watch from the user's side | Learning about problems from customers | Earlier detection, fewer surprises for customers |
| P10: standardise, then automate | Repetitive manual work, human error | Staff hours freed, more consistent results |
| P23: cost and expiry | Surprise bills, expired licences and certificates | Predictable spending, fewer outages caused by a forgotten date |
| P11: boring is a feature | Setups only one person understands | Easier to hire for, support and replace |
| P14, P17: written records and decisions | Knowledge in one person's head | Faster onboarding, easier audits, less key-person risk |
| P19: AI as a source | Acting on confident wrong answers | Less work done for a wrong reason |

The pattern: good engineering turns rare, expensive surprises into smaller, planned costs.

### P24. Requirements first, then the design, then the tool.
Start with the business question, not the technology: who uses this, what must never be lost, how long may it be down, what may it cost? Then choose the design, and then the tool that fits it. After it runs, measure it against those requirements and adjust.

### P25. Buy the resilience the failure costs.
Everything fails at some point: a disk, a server, a building, a whole region. Find each single point of failure and ask what losing it would cost. Removing it costs money too: a second server, a second site, standby capacity. Sometimes a tested backup is enough. Sometimes recovery in another location is needed. Sometimes zero interruption is worth paying for. Spend where the cost of failure is higher than the cost of protection, and write down the risks you chose to accept.
