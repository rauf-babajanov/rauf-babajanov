# Hi, I'm Rauf

I've worked for eight years in a large multinational under strict compliance rules, and for almost two years I ran my own small IT business next to it. For my clients in Germany and Poland I set up and ran their whole IT: the move to Microsoft 365, Windows laptops and PCs, Intune and Entra ID, security keys, printers, Wi-Fi and the office network.

Now I'm looking for my next role in endpoint, Microsoft 365 and identity administration, in a bigger environment where I can go deeper.

I build the engineering mindset first and the tools second. Tools change every few years. How a device finds its domain, how a user gets exactly the access they need, and how a laptop is kept secure and up to date do not.

I use AI every day as a tool, not as the decision maker. It searches, explains and drafts. The architecture, the security guardrails and the final call stay with the engineer. The post-mortem below shows a real example of why.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-raufbabajanov-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raufbabajanov/)

## Experience

TELUS Digital (CCC Essen Digital GmbH), Essen · Content Moderator, with time as subject-matter expert · 2018 to 2026
- Eight years in a large multinational, in a multilingual, high-volume team that worked under strict data security and compliance rules.
- As a subject-matter expert I took the difficult and escalated cases, helped colleagues apply the policies the same way, and reported where a policy was unclear.
- This is where I learned why process, clear ownership and good records matter. A decision that is not documented cannot be checked or defended later.

Own IT services business (UG), January 2025 to September 2026 · IT administration for small companies as a contractor, part-time next to my main job
- I ran the business side myself: what the client needs, what is in and out of scope, the price, the contract and the invoice.
- Small clients do not need a full-time IT person. They need someone who sets things up properly once, so it keeps working and stays cheap to run.

Client: Uniflucht · Office of about 10 people (hybrid work), Germany
- Moved the office to Microsoft 365: bought and assigned licences, set up Office and Outlook on the Microsoft 365 subscription, with no own mail servers to run.
- Prepared and imaged the computers, and enrolled Windows devices in Intune and Entra ID.
- Rolled out a password manager (Bitwarden) with YubiKey security keys.
- Set up the office network: router with a MAC address allowlist, a separate guest Wi-Fi, and the wireless office printer.
- On-site support, plus a remote-access setup so most problems could be fixed without travelling.

Client: Yelofun Travel Agency · Small travel company, Poland, fully remote
- Supported Microsoft 365 and the company laptops, fully remote.
- Kept devices updated and secure: access problems, Windows updates, basic Microsoft Defender settings.
- Managed the company password manager, and a YubiKey for a travel laptop.

## Why I build a lab when I've done this at work

Two reasons. Work systems belong to the customer, so I can't show them. And small companies use only a part of what Intune and Entra ID can do. The lab keeps my skills current with how Microsoft works today, and every stage leaves public proof.

## What I'm building

[`admin-lab`](https://github.com/rauf-babajanov/admin-lab): one small company, `corp.atlas.test`, built on a single laptop, from the ground up to the cloud.

1. Done (stages 1 to 8): domain controller with Active Directory and DNS, OU design and security groups, 25 users created by an idempotent PowerShell script from CSV, a Windows 11 client joined to the domain, and Group Policy proven from both sides: the user it must hit and the user it must not hit.
2. Now: rebuild the whole domain from one script, finish file permissions and break-and-fix drills.
3. Next: the cloud on top. Entra ID with Cloud Sync, hybrid-joined and cloud-only Windows 11 devices, Intune enrolment, Autopilot, compliance and Conditional Access, app deployment, Windows update rings and endpoint security.

Every stage has a decision record, proof that it works, a way to roll it back, and a runbook when something broke.

## Writing

[Engineering Principles: How to Learn, How to Build](engineering-principles.md)
The standard I hold myself to, from how I learn to what good engineering is worth to a business. It names no tools or vendors, so it stays useful when the tools change.

[When the Model Argues With the Technician](ai-failure-postmortem.md)
An AI assistant got a routine Windows problem wrong four times, argued with me after I corrected it, and nearly talked me into rebuilding a machine that was fine. Why AI must stay a tool, and the engineer must stay in control.

## Why it matters to a business

I studied business before infrastructure, and my AWS studies taught the same lesson: infrastructure is a business decision first. A lost laptop, a leaver who still has access, or an update that breaks 50 PCs is a cost, not only a ticket. What must the service promise (SLA)? How fast must it recover, and how much data may it lose (RTO, RPO)? What does it cost to own (TCO), and what does it return (ROI)?

The full mapping from engineering practice to business value is in my [principles](engineering-principles.md#vi-why-it-pays).

## Skills

From work: Microsoft 365 administration and licensing · Windows 10/11 · Intune and Entra ID device enrolment · Imaging and deployment · Microsoft Defender basics · Password manager rollout · YubiKey / FIDO2 security keys · Router, Wi-Fi, guest network and printer setup · Remote support

From the lab: Active Directory · DNS · Group Policy · Share and NTFS permissions · PowerShell · Hyper-V · Git

Going deeper now: Hybrid identity and Cloud Sync · Autopilot · Compliance and Conditional Access · App and update management · BitLocker, LAPS, Defender for Endpoint

Later: Linux, deeper networking, automation.

## Certifications and education

- MD-102: Microsoft 365 Certified: Endpoint Administrator Associate (exam planned February 2027)
- Microsoft 365 Certified: Fundamentals
- Google IT Support Professional Certificate
- AWS Certified Solutions Architect, Associate, and AWS Certified Cloud Practitioner (earned 2022, expired 2025)
- B.A. Business Administration with Informatics, FH Südwestfalen, 2022
- B.A. Journalism, Baku State University. It still helps: a good incident note and a good news story both separate facts from assumptions.

## Languages

Russian (native) · English (fluent) · German (B1, improving) · Turkish (conversational)

## Looking for

An IT administrator role in endpoint, Microsoft 365 or identity management, in Germany or with an international team. A team where careful troubleshooting and clear documentation matter.

[LinkedIn](https://www.linkedin.com/in/raufbabajanov/)
