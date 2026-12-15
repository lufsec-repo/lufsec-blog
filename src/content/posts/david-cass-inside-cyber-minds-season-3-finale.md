---
title: "Inside Cyber Minds S3 Finale: David Cass on What a Winning CISO Looks Like"
slug: "david-cass-inside-cyber-minds-season-3-finale"
pubDate: 2026-12-15T14:30:00-05:00
author: "Luciano Ferrari"
description: "The Season 3 finale of Inside Cyber Minds: David Cass, President of CISOs Connect and former Federal Reserve regulator, on crypto speed, AI guardrails, OT you can't patch, and how CISOs talk to boards."
tags: ["Inside Cyber Minds", "CISO", "AI Security", "Crypto Security", "OT Security"]
tagSlugs: ["inside-cyber-minds", "ciso", "ai-security", "crypto-security", "ot-security"]
image: "https://i.ytimg.com/vi/JEZxH_DCnPI/maxresdefault.jpg"
imageAlt: "David Cass on Inside Cyber Minds Season 3 finale with Luciano Ferrari"
---

This is the last episode of Season 3 of Inside Cyber Minds, the season we recorded entirely on site at Black Hat and DEF CON in Las Vegas. Shorter, focused conversations instead of our usual hour.

To close it out, I sat down with **David Cass**: a CISO who has led security in the crypto and digital-asset world (including as Global CISO at the market maker GSR), President of **CISOs Connect**, Harvard faculty, and a former cyber regulator at the **Federal Reserve Bank of New York.** He has seen security from both sides of the table: the one writing the rules and the one being held to them.

Here's what stood out.

<div class="embed"><iframe src="https://www.youtube-nocookie.com/embed/JEZxH_DCnPI" title="Inside Cyber Minds S3 finale with David Cass" loading="lazy" allowfullscreen allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe></div>

## Crypto Moves at a Different Speed

David's view: strong fundamentals are the same everywhere. What changes in crypto is **pace.**

In traditional finance, an alert hits the SIEM and you have time to investigate before money moves. In crypto, depending on the event, you can be looking at **monetary loss within about ten minutes.** Blocks get written fast, and transactions don't wait for your triage queue.

It also changes the CISO's relationship with the business. As David put it, ransomware isn't the main worry for a crypto company. If an attacker gets that deep, **they're going to rob you.** That forces security to be woven into the business from day one, not bolted on later.

And the threat model is different in ways traditional bankers would find shocking. Crypto firms run on tools like **Telegram and Discord**, tools you'd never be allowed to touch in a regulated bank. That raises hard questions about trade surveillance and monitoring, depending on who your regulator is.

His take on the biggest misconception? Crypto still isn't ready for mass adoption. His test: could you explain a MetaMask wallet to your mom or your grandparents? When it's as easy as an ATM card, participation will follow. For now, much of the action is the big financial institutions tokenizing real-world assets.

## Why Market Makers Matter for Security

When a market maker gets hit, the damage isn't contained to one firm. Market makers help bring new protocols and tokens into the ecosystem. **Every big attack on a new protocol undermines trust in the whole environment.**

Part of being a good market maker, David said, is making sure new products are actually ready, so nobody walks in and gets robbed on day one.

## The Gap CISOs Connect Is Trying to Fill

David leads CISOs Connect, a community built around developing CISOs, not selling tech to them.

The reason: **CISO accountability has gone up.** Things can go wrong, laws can be broken, and CISOs can face personal consequences. So the community focuses on the skills nobody teaches in a technical career:

- Understanding **cyber insurance** and **D&O insurance**
- Presenting to the **board**
- Reading the **P&L** and understanding the business
- Working with **legal**, the **CEO** and **crisis communications** teams

David sees two kinds of CISOs: deeply technical leaders who struggle to frame risk for a board, and business leaders who can frame the risk but can't solve it technically. Both need to close the gap.

And the stakes are real. As he said, that board meeting is often a **one-time opportunity.** Blow it, and you don't get invited back.

## What CISOs Are Really Worried About: AI

No surprise here. AI is the universal worry, and David compared it to the cloud cycle: everyone said "no," and then suddenly everyone was there. So many products now ship with AI embedded that organizations are using it whether they planned to or not.

The CISO's job is to help the business use these tools **without** risking intellectual property, creating regulatory exposure or losing data.

On the attacker side, his point was sobering: vendors are putting guardrails around AI, but **those guardrails are still fairly easy to defeat.** An attacker can split an attack across several AI products and build it up slowly, so no single guardrail trips.

## Agents, MCP and the Blast Radius Problem

Where is AI changing the defensive playbook most? David pointed straight at access control:

- Getting back to **attribute-based access control**
- **Tokenizing access** with very short time-to-live
- Making sure every **MCP server** deployed "left, right and sideways" has **limited rights**
- Being able to **revoke tokens fast** when something looks wrong

The hard part is agentic systems. When agents call other agents, sometimes out of sequence, **it's very hard to predict the blast radius.** Least privilege isn't new advice, but in an agentic world it's the thing standing between a bad prompt and a bad day.

## OT: Security for Systems You Can't Patch

Operational technology is a different world. Equipment stays in service for **15 to 30 years** with very limited logic. Many protocols can't enforce encryption at all.

So OT security often means **putting wrappers around systems** instead of fixing them. Even when patching is possible, it may only happen during a planned outage once a year. And the scanning we take for granted in IT can be **noisy enough to trip OT equipment and cause shutdowns.**

What worries him most is that OT runs most critical infrastructure: water, electricity, the big utilities. Those environments need security leaders who actually understand OT, not IT playbooks copied over.

## What a Winning CISO Looks Like

This was my favorite answer, and it's the one that opens the episode:

> "Good security hygiene is the foundation."

Most successful attacks aren't exotic. There's a reason the OWASP Top 10 has looked familiar for years: we keep repeating the same fundamental flaws. Build the foundation first, then add tools that give you an advantage. **Without the foundation, there isn't a tool in the world that will save you.**

## Where the CISO Role Is Going

After SolarWinds and the Uber case, the CISO role moved from technical gatekeeper toward the boardroom and the regulators. David thinks AI is pushing it even further.

Deploying AI well needs business ownership, security ownership and enterprise tech ownership at the same time. So roles are starting to merge: CISO with CTO, CISO with CIO, CISO with data or AI leadership. His advice: keep learning, because this field rewards people who never stop.

Who moves faster with AI, attackers or defenders? Attackers, he said, for the same old reason: defenders protect everything, attackers need one way in.

But he also warned about a defender mistake: **using AI to replace experienced people.** A general-purpose model is no match for someone with 15 years of context. Give that expert AI, and you get a much better outcome. Replace them, and you lose your corporate knowledge.

## Advice for Technical Leaders Moving Toward the CISO Seat

If you're technical and want to step into a strategic, board-facing role, David's highest-leverage move is simple: **translate everything into operational risk.**

A board doesn't care about reflected XSS or SQL injection. It cares that regulated data is at risk, that fines are possible, or that the company could end up "on the cover of the Wall Street Journal for all the wrong reasons." Explain what's at risk, how you fix it, and **what residual risk remains**, because there's always some.

And what should you stop doing? As an engineer by training, he admits it: **stop letting perfection get in the way of progress.** If you wait for the perfect way to roll out AI or any new technology, your organization has already lost.

## Rapid Fire

- **Harder unsolved problem: crypto or traditional finance?** Crypto, because of how fast everything moves.
- **Most dangerous assumption CISOs make about AI?** Too much trust in the product.
- **Red team or blue team?** Right now, red team.
- **One policy change that would move the needle on critical infrastructure?** A true universal baseline in the US, building on the existing presidential directives and executive orders. Most US critical infrastructure is privately held, which makes requirements harder to enforce than in countries where it's government-owned.
- **Is AI helping attackers or defenders more today?** Attackers.
- **What he loves about DEF CON:** people who think like hackers. We design systems for how they're supposed to work. DEF CON is where you see the abuse cases nobody inside the organization thought of.

## Thank You for Season 3

That's a wrap on Season 3. Thank you to every guest and everyone who watched. **Season 4 is coming in early 2027.**

👉 [Subscribe on YouTube](https://www.youtube.com/@lufsec?sub_confirmation=1) so you don't miss it, and catch up on the full season in the [Inside Cyber Minds tag](/tag/inside-cyber-minds/).

## Keep Learning

David's warning about AI guardrails being "fairly easy to defeat" is exactly what I teach hands-on.

🎓 **[Prompt Injection & LLM Hacking: Hands-On AI Red Teaming](https://www.udemy.com/course/prompt-injection-llm-hacking/?referralCode=56D5BA26BA261DEB0E3B)**, my course on Udemy.

🛡️ More training: [lufsec.com/courses](https://www.lufsec.com/courses/?utm_source=blog&utm_medium=post&utm_campaign=inside-cyber-minds&utm_content=david-cass-finale)

Which of David's answers hit closest to home for you? Tell me in the [YouTube comments](https://youtu.be/JEZxH_DCnPI). I read every one.
