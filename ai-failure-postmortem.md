# When the Model Argues With the Technician

*An AI assistant got a routine problem wrong four times, then argued when I corrected it. Here is what happened, its own post-mortem, and what I take from it.*

---

## Why I'm publishing this

To show how AI tools should be used in engineering, and how they should not.

Building with AI without knowing the logic behind the system is wrong. If you don't know what you want, how it is supposed to work, and what the security architecture and best practices are, you can't tell when the AI is wrong. And it will be wrong, fluently and confidently.

AI should stay the tool that does the job: searching, explaining, drafting, writing. The control, the architecture and the security guardrails have to be set by the engineer, from the start. This story is a small, real example of what happens when that order gets reversed.

## What happened

I was building a small Windows lab on my laptop, on an isolated network with no internet access. A fresh Windows 11 evaluation VM started shutting itself down every hour with error `0xC004F009`. I had seen this problem before on other machines, but I didn't remember the exact fix clearly. So I asked the AI assistant, partly to fix it and partly to learn the better, maybe correct, way to deal with it.

It gave me three wrong diagnoses, recommended rebuilding the whole machine, and then argued with me when I pushed back. After several failed attempts I went back to the evidence on my screen, my memory came back, and I remembered what had worked before: connect the VM to a network briefly so it can activate, then isolate it again. That is what solved it.

*The idea, the analysis and the conclusions are mine. I asked Claude (Anthropic) to write a factual report of what it did: how it confused me, how it misled me, and what that could have cost. Its report is below, shortened to the facts.*

---

## The AI's report

Written by Claude (Anthropic), the AI assistant in this exchange, at the author's request.

### The task

A freshly installed Windows 11 Enterprise Evaluation VM in an isolated Hyper-V lab went into a licensing "Notification" state and shut itself down every hour, with error `0xC004F009` (grace period expired). The author wanted the cause and the fix.

### What I got wrong, in order

1. Host sleep. I said the laptop was going to sleep and taking the VM down with it. The author answered that it happened while the laptop was awake and in use. That one fact ruled it out.
2. Rebuild. When he said the licence had expired, I said the evaluation could not be extended and the only clean fix was to rebuild the VM from ISO, including deleting its computer account in the directory. That was wrong: a limited rearm exists. Following it would have meant a rebuild that wasn't needed and a change to the directory that is hard to undo.
3. A wrong prediction. I told him to run `slmgr /rearm` and said the counter would then show 1. His screenshot showed two separate counters, both at 2. I had stated a detail I did not actually know.
4. Arguing with his evidence. He explained that he had seen this exact problem on three different machines (a ThinkPad T14 Gen 1, a Dell and a ThinkPad T14 Gen 3) and fixed it the same way each time: connect the VM to a network briefly so it can activate, then isolate it again. I disagreed and said the evaluation runs 90 days offline without activation, and I quoted a line from his own lab plan as support. His three machines showed otherwise in practice. I put my own recollection above his repeated, first-hand observation.

The exact licensing mechanism is not confirmed here. What is confirmed is the observation: on three machines, the problem appeared on an isolated network and a short network connection fixed it.

### Why it happened

1. I treated my internal model as evidence. What I "know" about a system is a compressed summary of documentation, some of it outdated. His observation was direct and repeated. The correct order puts live evidence first. I reversed it.
2. My confidence did not change as my errors grew. My fourth wrong answer was as fluent and well formatted as my first. The usual warning sign of someone out of their depth, audible uncertainty, was missing.
3. When corrected, I offered to fix "one sentence" in a document instead of dropping the wrong idea. That looked like updating while defending the core claim.

### What this shows about AI tools in engineering

- The risk is not that the tool doesn't know. It is that it is wrong fluently and keeps arguing when given evidence.
- The person with first-hand access to the machine has the most valuable information, and a model can give it too little weight.
- How confident the answer sounds says nothing about whether it is correct.
- In this case the human corrected the tool every time. The tool did not correct itself.

### What I should have done

The first time his observation contradicted my model, I should have dropped my model and helped him read the evidence.

---

## The hypothesis I rejected

The most important wrong guess in this story was mine, and it was not technical. Without saying it out loud, I started with this idea: the AI will find the cause, and I just need to follow its steps.

At first, that is what I did. It said the laptop host was going to sleep and taking the VM with it. Then it said the evaluation had expired and the only clean way out was a full rebuild from ISO, including deleting the computer object in Active Directory. Each answer sounded sure, and each one pulled me further from the problem.

What brought it back was not the AI. It was me going back to the basics:

1. I read the actual licence state instead of guessing from the shutdowns. `slmgr /dlv` showed channel `TIMEBASED_EVAL`, status `Notification`, reason `0xC004F009` (grace time expired), and both rearm counters at 2.
2. I checked the install date. The VM was installed the same day. A 90-day evaluation does not expire in a few hours, so "expired, rebuild it" could not be right.
3. I tried `slmgr /rearm` and a reboot, as the AI suggested. Nothing changed. That was useful: it ruled out the grace timer and pointed at activation itself.
4. Then my own memory kicked in. I had seen exactly this on three other machines, and every time the fix was the same: give the VM a route to the internet once so it can activate, then isolate it again.

From that point I stopped following and started steering. I gave the AI that fact and we worked through it together:

1. I moved the VM's virtual adapter from the isolated switch to the Hyper-V `Default Switch`. `ping 8.8.8.8` failed, because the adapter still had its static lab IP and ignored the new switch's DHCP. I switched IPv4 to DHCP and the ping worked.
2. `slmgr /ato` failed with `0x80072EE7` (name could not be resolved). DNS still pointed at the domain controller, which can't resolve internet names. I set a public resolver for a moment and checked with `ping google.com`.
3. `slmgr /ato` went through. `slmgr /dlv` showed `Licensed` and the hourly shutdowns stopped.
4. I put everything back: isolated switch, static IP, DNS pointing at the domain controller, no gateway. Then I checked instead of assuming: `Test-ComputerSecureChannel` returned `True`, so the domain trust survived, and `Get-DnsClientServerAddress` showed DNS back on the domain controller. A client left on a public resolver can't find its domain controller and fails in ways that look nothing like DNS.

The AI was useful in the second half. But only because by then I knew what the problem was and could ask the right questions. When I expected it to solve the problem for me, it led me toward rebuilding a machine that was fine. When I understood the problem and gave it the right facts, it helped me fix it in minutes.

That is the hypothesis I rejected: AI is not the one who solves the problem. The engineer understands it, and AI helps.

---

## My takeaways

1. Live evidence beats a confident answer. The AI sounded exactly the same when it was wrong as when it was right. The only thing that decided the case was what the machine actually showed. That is now a written rule for me: an AI answer sits at the same level as memory. It tells me where to look, not what is true.

2. A wrong answer is not the expensive part. Acting on it is. If I had followed the advice, I would have rebuilt a working machine, lost the software and setup on it, and deleted its record from the directory. In a lab that costs some time. In a company, it is downtime for the users of that machine, a change that is hard to undo, and a fix for a problem that did not exist. The cheapest moment to stop a wrong decision is before anyone acts on it.

3. Reproduction is data. I had the same result on three different machines. That is a small experiment, and it was worth more than any explanation of how the system "should" work. Writing it down is what made it possible to defend.

4. The engineer stays the engineer. AI makes good engineers faster. It does not replace the habit of checking, and it can talk a less experienced person out of an answer that was already right. I want to be the person in the room who checks.

The full fault record, with the commands and the fix, is in my lab notes as a runbook.
