---
title: "Thousands of AI Agents Are Exposed on the Internet: Avishai Efrat on Agentic Recon"
slug: "avishai-efrat-zenity-exposed-ai-agents"
pubDate: 2026-12-01T16:15:00-05:00
author: "Luciano Ferrari"
description: "Zenity's Avishai Efrat found thousands of AI agents exposed on the open internet. How attackers find and map them, and what defenders should do first."
tags: ["AI Security", "AI Agents", "Recon", "OSINT", "Podcast", "Inside Cyber Minds"]
tagSlugs: ["ai-security", "ai-agents", "recon", "osint", "podcast", "inside-cyber-minds"]
image: "/content/images/2026/12/avishai-efrat-thumbnail.webp"
imageAlt: "AI Agents Exposed: Avishai Efrat on Inside Cyber Minds"
---

Companies are shipping AI agents faster than they can secure them. Copilots, custom agents and AI backends are getting wired into real data and real permissions, and a lot of them are reachable from the open internet without their owners realizing it.

Avishai Efrat has been measuring exactly how many. Avishai is a Senior Security Researcher on the AI red team at Zenity Labs, and at DEF CON's Recon Village he and his colleague Roey Ben Chaim presented "Total Recon": research showing how they found thousands of exposed AI agents in the wild. I sat down with him onsite at DEF CON for this episode of Inside Cyber Minds.

<div class="embed"><iframe src="https://www.youtube-nocookie.com/embed/do2TjyaIlkk" title="Inside Cyber Minds S3E15: Avishai Efrat" loading="lazy" allowfullscreen allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe></div>

**▶️ Watch the full episode:** [Inside Cyber Minds S3E15 with Avishai Efrat on YouTube](https://www.youtube.com/watch?v=do2TjyaIlkk)

## Agents Are Attack Surface

When Avishai says he found thousands of agents, he means agents as attack surface. His focus is what he calls agentic recon: taking attacks out of the lab and understanding how real attackers find and use these systems.

The way an attacker approaches an exposed agent will feel familiar to anyone who has done external recon:

1. **Find the resource.** Locate an agent that is exposed, works for unauthenticated users, and actually functions.
2. **Map its capabilities.** Once you find it, you want to know what it can do, because that's what decides the impact.

That second step is where it gets uncomfortable. In their research, the team found agents with impactful tools left open, and data leaks that included sensitive information and embedded contracts. Those findings were disclosed.

## A Recon Trick Most Defenders Haven't Considered

My favorite detail from the conversation: you don't always need a scanner to find agents.

Many agents are deployed by embedding them as an iframe inside another website. That leaves a trail. Avishai's team used a backlink search engine, the kind marketers use to see who links to whom, to search for those embeds. A query that takes seconds can surface a long list of live agents.

That's not what the tool was built for, and that's the point. The resources are already out there. Recon is about asking the right questions of data that already exists.

## From Anti-Bot to Agent Security

Avishai's path into this work explains a lot about how he approaches it. Before Zenity, he spent about three and a half years at Akamai in web security and anti-bot protection, studying attacker behavior at internet scale. Anti-bot work forces you to understand how humans behave and how bots imitate them, and it trains you to think in data.

Before that, he worked on data leak discovery and recon-based vulnerabilities from an external attacker's point of view, things like database misconfigurations and subdomain takeovers. He took that same method and applied it to agents: reverse engineer how the platform hosts its resources and handles authentication, then decide whether to scan actively or lean on open source intelligence.

His view is one I share: agentic security isn't a separate universe. It borrows from AppSec, web security, SaaS and API security, and LLM inference. Whatever you've done before in security will help you here.

He also came to security from an unusual place. He's a musician who studied mass communication before moving into computer science and data engineering. He calls it a renaissance path, and he credits it with making him comfortable jumping into things he knows nothing about yet, which is most of security research.

## Where Defenders Should Focus

I asked what defenders are missing. Avishai's honest answer is that the industry is still learning, because "an agent" is really many components connected together. The areas he sees defenders starting to take seriously:

- **Forensics and threat intelligence** for agentic systems, which he says aren't mature yet.
- **Supply chain**, including the skills and plugins agents load.
- **Agent identity.** Too many people give an agent their own credentials and share them across agents. That's a bad practice, and the industry is only now standardizing what good looks like.

On the supply chain point, Zenity announced **AI Total** at DEF CON, a service that detonates agent skills at runtime to assess their risk.

## The Attacks We're Not Ready For

Prompt injection may never be fully solved, and Avishai was frank about that. But the class of attack he worries about most is the kind that needs deep forensics to uncover: dormant persistence hidden in an agent's memory or in a skill, or malware tied to the AI system itself. Many organizations don't yet have the visibility to catch that.

And because agents are so capable and get connected to everything, the impact of the initial access can be large.

## How to Break Into AI Security

For security people who want to specialize in AI red teaming, Avishai splits defenses into two kinds:

- **Soft guards** are the model-level defenses. If prompt-level filtering is the only defense, a determined tester will eventually get past it with prompt injection and jailbreaking.
- **Hard guards** are the traditional controls around the model: authentication, API security, web application security. Getting past those takes classic hands-on skill.

His advice: learn how LLMs actually work, practice adversarial techniques, build your own projects, use CTF platforms, try bug bounty and disclosure where it's allowed, and reach out to people in the community. He called the security community's openness one of the best things about the field, and I agree.

## Rapid Fire

- **Most dangerous default in AI deployments:** "YOLO mode," meaning no human in the loop and excessive agency. Close behind: credential sharing across agents.
- **Red team or blue team:** He's red team, but says blue team is the more essential one for where the industry is today.
- **Strangest thing an attacker did on their honeypot:** Instead of just stealing inference, an attacker tried to use the honeypot agent as part of malicious infrastructure to attack a third party. It was blocked, and Zenity Labs documented it.
- **Is AI helping attackers or defenders more?** Both. It changes the rules of the game for everyone.

Learn more about Avishai's research at [Zenity Labs](https://labs.zenity.io/).

## Build the Skills Behind the Conversation

If AI agent security is where you want to go, start with the fundamentals Avishai described: how these systems work, and how attackers think about them.

🛡️ **Free: the LLM Security Cheat Sheet.** The prompt-injection and AI-agent attacks every defender should know, on one page: [Get it here](https://www.lufsec.com/products/digital_downloads/llm-security-cheat-sheet?utm_source=blog&utm_medium=post&utm_campaign=ai-security&utm_content=s3e15)

🎯 **New to the field?** Grab the free **Cyber Security Career Guide**: the roles, skills, certifications, and the shortest route in, plus a free lesson from the LufSec course library. [Get the free Career Guide](https://www.lufsec.com/products/digital_downloads/cyber-security-career-guide?utm_source=blog&utm_medium=post&utm_campaign=career-guide-funnel&utm_content=s3e15)

👉 Ready to get hands-on? [Browse LufSec courses](https://www.lufsec.com/courses/?utm_source=blog&utm_medium=post&utm_campaign=career-guide-funnel&utm_content=s3e15-course)

## Listen on Your Favorite Platform

Inside Cyber Minds is available wherever you get your podcasts: [YouTube](https://youtube.com/@Lufsec), [Spotify](https://open.spotify.com/show/6hWg94SxRjHUMCMXoKutlc), [Apple Podcasts](https://podcasts.apple.com/us/podcast/inside-cyber-minds/id1851011640), [Amazon Music](https://music.amazon.com/podcasts/87069409-9772-4c83-821a-d5607e52be51/inside-cyber-minds), and [Audible](https://www.audible.com/podcast/Inside-Cyber-Minds/B0G15CT6R1?source_code=ASSGB149080119000H&share_location=pdp).

*Inside Cyber Minds is a cybersecurity podcast by LufSec, hosted by Luciano Ferrari. Each episode is a deep, unscripted conversation with hackers, CISOs, researchers, founders, and security leaders.*
