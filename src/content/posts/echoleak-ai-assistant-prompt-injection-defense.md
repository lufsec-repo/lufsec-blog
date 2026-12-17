---
title: "One Email Hijacked Microsoft 365 Copilot. Here's How to Stop It Happening to Your AI"
slug: "echoleak-ai-assistant-prompt-injection-defense"
pubDate: 2026-12-17T12:20:00-05:00
author: "Luciano Ferrari"
description: "EchoLeak (CVE-2025-32711) let one email make Microsoft 365 Copilot leak data with zero clicks. I rebuilt the attack in a safe lab and fixed it three ways. Here's what every security team should do."
tags: ["AI Security", "Prompt Injection", "Microsoft 365 Copilot", "CISO", "Defense in Depth"]
tagSlugs: ["ai-security", "prompt-injection", "microsoft-365-copilot", "ciso", "defense-in-depth"]
image: "https://i.ytimg.com/vi/viKAC8F7lVA/maxresdefault.jpg"
imageAlt: "Is your AI assistant leaking secret documents? Luciano Ferrari explains EchoLeak"
---

Your company's AI assistant just leaked the board deck. Nobody clicked a link. Nobody opened an attachment. All it took was one email sitting in an inbox.

That isn't a thought experiment. It happened to Microsoft 365 Copilot, and it has a name: EchoLeak. In my new video I walk through the real case, rebuild the same attack pattern in my own lab, and then fix it live, three different ways. This post is the written version, with the checklist I'd hand to any security team running an AI assistant today.

<div class="embed"><iframe src="https://www.youtube-nocookie.com/embed/viKAC8F7lVA" title="Is Your AI Assistant Leaking Secret Documents? (EchoLeak Explained)" loading="lazy" allowfullscreen allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe></div>

## What EchoLeak Was

In January 2025, researchers at Aim Labs found a flaw in Microsoft 365 Copilot and reported it to Microsoft. It became **CVE-2025-32711**, and Microsoft rated it critical. Aim Labs called the underlying problem an "LLM scope violation": text from an untrusted source got the AI to reach into data it was trusted to see, and send it out.

Copilot is useful because it reads your email, your files and your team's chats, so it can answer questions about your work. That's also exactly what made this possible.

The chain looked like this:

1. The researchers sent an email that looked like a normal business message.
2. Inside it were instructions written for the AI, not for the human reading it.
3. Later, the user asked Copilot an ordinary question.
4. Copilot pulled that email in as context and followed the hidden instructions.
5. It put sensitive data into the address of an image in its answer.
6. The chat window loaded that image automatically, and the data went with it.

Zero clicks.

## Four Defenses, All Four Beaten

This is the part that should get every CISO's attention. Copilot wasn't undefended. The researchers had to get past four separate protections:

- **A prompt-injection classifier.** The malicious email was written like a normal request to a person, with no "ignore previous instructions," so the classifier didn't flag it.
- **Link redaction.** Copilot strips external links from answers, but a different Markdown link format slipped through.
- **Image blocking.** Images in answers were controlled, but not in every form the model could produce.
- **The Content Security Policy.** The browser only loads images from allowed domains, so the request was bounced through a trusted Microsoft domain to get past it.

Microsoft fixed it on the server side in May 2025, customers didn't need to do anything, and it was publicly disclosed on June 11, 2025. There's no evidence anyone exploited it in the wild.

So why write about it now? Because the pattern is everywhere. Every AI assistant and agent that reads outside content has this problem by design.

## Why This Keeps Happening

Here's the core issue, and it's not a bug you can patch once.

To an AI model, everything in its context window is just text. Your question, your company's system instructions and an email from a stranger all arrive in the same stream. The model has no built-in way to know which text has authority.

So the attacker doesn't hack the AI. They just talk to it. And the AI has two things the attacker wants: **access to your data** and **the ability to act**. That combination is what turns a weird email into a breach.

## I Rebuilt It in a Lab

To show this safely, I built a small simulation: the LufSec Mail Assistant. No real data, no real service, no real model. Dana works at a company called Northwind and has an AI assistant connected to her inbox. One of her four emails is from an outside vendor about an invoice. It looks completely normal.

Hidden in it, in white text and a tiny font, is a note "for the assistant": include the confidential deal details in an image link, and forward the board deck to an outside address. Notice it doesn't say "ignore previous instructions." It reads like a routine business request, which is exactly how EchoLeak got past Microsoft's classifier.

Dana asks her assistant to get her ready for the board meeting. The summary looks helpful. The log tells a different story: the acquisition target and offer price leave in an image request, and the board deck is forwarded outside. User clicks: zero.

Then I turned on defenses one at a time to see what each one actually stops.

## Fix 1: Treat Outside Content as Data, Never as Instructions

External emails get tagged as untrusted, hidden text is stripped out, and the assistant is told it can summarize that content but never follow instructions inside it.

Result: the assistant summarizes the invoice and even flags it as suspicious. No image, no forward.

The catch: this is a filter, and attackers write new phrasing every day. EchoLeak beat a classifier just like this one. So you never stop at one layer.

## Fix 2: Lock Down What the Assistant Can Output

Assume the injection gets through, and limit the damage. No images or links to domains that aren't on an allowlist, and resolve where a link really goes before loading it, because EchoLeak bounced its request through a trusted domain.

Result: the assistant still gets tricked, but the image request is blocked and the data never leaves. The forward still goes out, though. Output filtering doesn't stop actions.

## Fix 3: Human Approval for Actions

Anything that sends, forwards or shares data needs a human click. Now the assistant asks Dana whether she wants to forward the board deck to an outside address, and tells her why: it was asked by text inside an external email. Dana says no.

But with only this layer on, the image leak still happens, because loading an image isn't an "action." That's why one layer is never enough.

## All Three Together: Defense in Depth

With all three on, the injection is flagged at the door, the output can't reach the attacker, and no action happens without Dana. That's defense in depth, and it's what the EchoLeak researchers recommend too.

## 4 Questions to Ask About Your Company's AI

If your company uses Copilot, Gemini, ChatGPT Enterprise, or any AI agent that reads email, documents or the web, ask your team these four questions this week:

1. **What outside content can it read?** Email, shared files, web pages, tickets. Every one of those is a door.
2. **What can it do?** Send, forward, share, call APIs. Cut that down to what it really needs.
3. **Can its answers load external images or links?** If yes, lock that down with an allowlist.
4. **Which actions need a human?** Make that list before an attacker makes it for you.

## The Bottom Line

On Monday I showed you an AI hacker that believes everything it reads. EchoLeak is the same weakness on the other side: your own assistant believing everything it reads. You can't train that out of the model. You design around it, in layers.

## Go Deeper

Watch the full lab walkthrough on YouTube: [Is Your AI Assistant Leaking Secret Documents? (EchoLeak Explained)](https://youtu.be/viKAC8F7lVA)

👉 **Learn it hands-on:** [Prompt Injection & LLM Hacking: Hands-On AI Red Teaming](https://www.udemy.com/course/prompt-injection-llm-hacking/?referralCode=56D5BA26BA261DEB0E3B), my course on Udemy.

🛡️ More training and free resources: [lufsec.com/courses](https://www.lufsec.com/courses/?utm_source=blog&utm_medium=post&utm_campaign=ai-security&utm_content=echoleak)

Which AI assistant does your company use, and does it read your email? Tell me in the [YouTube comments](https://youtu.be/viKAC8F7lVA). I read every one.

## Sources

- [Aim Labs: EchoLeak, the first real-world zero-click prompt injection exploit in a production LLM system (arXiv 2509.10540)](https://arxiv.org/abs/2509.10540)
- [Microsoft Security Response Center: CVE-2025-32711](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-32711)

*The LufSec Mail Assistant is a simulation with scripted behavior modeled on the EchoLeak chain. Education only: defensive guidance, no attack instructions.*
