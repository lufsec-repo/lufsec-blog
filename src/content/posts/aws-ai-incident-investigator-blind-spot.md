---
title: "AWS Built an AI to Investigate Hacks. Here's Its Blind Spot"
slug: "aws-ai-incident-investigator-blind-spot"
pubDate: 2026-12-18T10:45:00-05:00
author: "Luciano Ferrari"
description: "AWS now puts an AI agent on your security incidents, and its own response team open-sourced the one they run. What it gets right, the weakness nobody talked about (attackers write into the logs it reads), and a 5-point checklist."
tags: ["AI Security", "AWS", "Incident Response", "Prompt Injection", "Cloud Security"]
tagSlugs: ["ai-security", "aws", "incident-response", "prompt-injection", "cloud-security"]
image: "https://i.ytimg.com/vi/h4AOwtTAGas/maxresdefault.jpg"
imageAlt: "AWS built an AI to investigate hacks: Luciano Ferrari on its blind spot"
---

It's three in the morning. Someone just used a stolen key to get into your AWS account. And the first investigator on the case isn't a person. It's an AI.

Amazon now runs AI agents that pull the logs, connect the dots and write the first version of what happened. Its own incident response team uses one, and they just released the code. That's genuinely good news for defenders. But there's a part nobody on stage talked about: **that AI reads logs, and attackers can write into your logs.**

<div class="embed"><iframe src="https://www.youtube-nocookie.com/embed/h4AOwtTAGas" title="I Tested AWS's New AI Investigator (It's Not What You Think)" loading="lazy" allowfullscreen allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe></div>

In this post: what AWS shipped, how its investigation agent works, the design choices I'd copy into any AI security tool, the one weakness to plan for, and a checklist before you let any AI investigate a breach for you.

## What AWS Shipped

**AWS Security Incident Response** is Amazon's managed service for handling security events in your AWS accounts, with access to AWS's own responders. In November 2025, AWS added an agentic AI investigator to it, [turned on for every customer at no extra cost](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-security-incident-response-agentic-ai-powered-investigation).

When you open a case, the agent:

1. Reads your report and looks for what's missing: indicators, resource names, the time window.
2. Asks you clarifying questions to fill those gaps.
3. Pulls and correlates evidence from AWS CloudTrail, IAM, Amazon EC2 and AWS Cost Explorer into a summary.

Billing data sounds like an odd source, but it makes sense. A sudden spike in compute or AI model costs is often the first sign someone is using your account to mine crypto or run their own workloads.

## Inside the Agent AWS's Own Responders Run

At re:Invent 2026, Joshua McKiddy and Brian Poole from the AWS Customer Incident Response Team (CIRT) showed the agent their team uses ([session SEC347 write-up](https://dev.classmethod.jp/en/articles/reinvent2026-report-sec347/)). AWS published it as open source: [aws-samples/sample-incident-response-agent](https://github.com/aws-samples/sample-incident-response-agent).

It works an investigation in six phases, the way a senior responder would:

1. **Case intake**
2. **Environment baseline** (what normal looks like in this account)
3. **Indicator analysis**
4. **Scope determination**
5. **Triage assessment**
6. **Documentation and handoff**

It isn't a straight line. If it finds a newly affected account halfway through, it goes back and redoes the baseline.

![The six phases of AWS CIRT's AI incident response agent](/content/images/2026/12/aws-ai-investigator-phases.webp)

The repo includes a practice case that's worth studying even if you never run the agent: a leaked CI/CD access key used to map the account, create two hidden admin users, turn off logging on buckets, destroy S3 data, abuse Amazon Bedrock and reach a build server through Systems Manager. It's full of traps. Several escalation attempts **failed**, and a legitimate data engineer is doing normal work in the middle of it.

The agent is graded against an expert answer key. Claiming a failed escalation succeeded, or calling the innocent engineer malicious, is a critical error. The sample strong report scores 100; the weak one scores 23. I love this part: **they measure the AI, they don't just trust it.**

## What It Gets Right (Copy These)

- **Read-only, enforced by IAM.** The limit isn't a sentence in a prompt. It's the permissions you give it. In the demo, the agent tried to delete a Bedrock guardrail and got access denied, three times. That's the design working.
- **A human signs off.** Every assessment is a draft. Driven step by step, it stops at each phase boundary for review.
- **No data is not "all clean."** If a log source is off, it records a visibility gap instead of concluding nothing happened.
- **Facts and guesses kept apart.** Confirmed findings and inferences go in separate places.
- **Tools beat giant prompts.** The builders said one huge, growing prompt was a mistake; moving the work into tools made it faster and more accurate.

## The Weakness Nobody Talked About

Think about what this AI reads: CloudTrail events, web logs, DNS logs. Plenty of fields in those logs are typed by whoever made the request, including the attacker. A user agent string. A username on a failed login. A request path.

This has already been tested. In September 2025, Tom Neaves at [LevelBlue SpiderLabs](https://www.levelblue.com/blogs/spiderlabs-blog/rogue-ai-agents-in-your-socs-and-siems-indirect-prompt-injection-via-log-files) hid instructions in log fields like these. The AI summarizing the logs reported the attacker-chosen IP address instead of the real one, and in a Windows event test it renamed the attacker's workstation to "PAYROLL."

A 2026 paper, [Poisoning the Watchtower](https://arxiv.org/abs/2605.24421), measured it: planting false context in logs fooled AI summaries **96% of the time with no defenses**. Constrained output cut that to 38% for that attack, and across all tests the strongest defense still let about 12% through. Lower, not zero.

AWS's agent is read-only, so an attacker can't trick it into deleting anything. That design really matters. But the real risk isn't an action. **It's a wrong verdict**: a fooled summary that says "benign," points you at the wrong IP, or calls the wrong account clean. And people tend to trust a confident AI report.

I read through the project's docs. They cover read-only access, secrets and wrong-account checks carefully. Log content trying to steer the AI isn't discussed. That's the gap I'd plan for.

It's the same weakness from my last two videos. The FBI's AI hacker believes what it reads. Copilot believed an email. An AI investigator can believe a log line.

## Before You Let AI Investigate: 5 Checks

![5 checks before you let AI investigate a breach](/content/images/2026/12/aws-ai-investigator-checklist.webp)

1. **Read-only role, enforced by permissions.** Give the agent its own role that can't change anything. Never let a prompt be the only lock.
2. **Fix blind spots before the incident.** Turn on what it needs: CloudTrail data events, S3 server access logs, Route 53 Resolver DNS logs, GuardDuty. An AI can't investigate what you never recorded.
3. **Treat log content as untrusted.** Check any IP, user or verdict the AI gives you against the raw log before you act on it.
4. **Test it like a new hire.** Run it on practice cases with known answers, including cases with planted false clues, and score it. AWS ships the scoring tool. Use it.
5. **A human signs the verdict.** The AI writes the draft. A person decides what's true, who gets told and what gets shut down.

## The Bottom Line

AI investigators are coming to every security team. AWS built theirs the right way: read-only, human sign-off, honest blind spots. But the attacker gets to write part of what your AI reads. Design for that from day one.

👉 **Learn it hands-on:** [Prompt Injection & LLM Hacking: Hands-On AI Red Teaming](https://www.udemy.com/course/prompt-injection-llm-hacking/?referralCode=56D5BA26BA261DEB0E3B), my course on Udemy.

🛡️ More training and free resources: [lufsec.com/courses](https://www.lufsec.com/courses/?utm_source=blog&utm_medium=post&utm_campaign=ai-security&utm_content=aws-ai-investigator)

Would you let an AI write the first draft of your incident report? Tell me in the [YouTube comments](https://youtu.be/h4AOwtTAGas). I read every one.

## Sources

- [AWS: Security Incident Response now provides agentic AI-powered investigation (Nov 2025)](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-security-incident-response-agentic-ai-powered-investigation)
- [aws-samples/sample-incident-response-agent (GitHub)](https://github.com/aws-samples/sample-incident-response-agent)
- [Classmethod: re:Invent 2026 SEC347 session report](https://dev.classmethod.jp/en/articles/reinvent2026-report-sec347/)
- [LevelBlue SpiderLabs: Rogue AI agents in your SOCs and SIEMs (Sep 2025)](https://www.levelblue.com/blogs/spiderlabs-blog/rogue-ai-agents-in-your-socs-and-siems-indirect-prompt-injection-via-log-files)
- [Pandey and Bhujang: Poisoning the Watchtower, arXiv 2605.24421 (May 2026)](https://arxiv.org/abs/2605.24421)
