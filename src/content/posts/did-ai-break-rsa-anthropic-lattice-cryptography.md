---
title: "Did AI Break RSA Encryption? What Anthropic's Lattice Papers Really Mean for Your Security Program"
slug: "did-ai-break-rsa-anthropic-lattice-cryptography"
pubDate: 2026-12-03T14:45:00-05:00
author: "Luciano Ferrari"
description: "No, AI didn't break RSA-2048. Anthropic's papers were about lattice cryptography, the math behind post-quantum standards. What happened, and 7 moves for security leaders."
tags: ["Cryptography", "Post-Quantum Cryptography", "Quantum Computing", "AI Security", "CISO"]
tagSlugs: ["cryptography", "post-quantum-cryptography", "quantum-computing", "ai-security", "ciso"]
image: "/content/images/2026/12/quantum-threat-ai-rsa.webp"
imageAlt: "Quantum Threat? Luciano Ferrari on AI, RSA and post-quantum cryptography"
---

Last weekend, the internet decided that AI had broken the encryption that protects your bank, your browser, and pretty much everything else online. Elon Musk said he'd heard it from a few people. Stocks moved.

Then Anthropic, the company behind Claude, published the actual research. It wasn't about RSA at all.

I'm a CISO and a hacker. In this post I'll walk through what really happened, explain the cryptography in plain English, and tell you exactly what I'd do this quarter if I were running your security program. The rumor was wrong, but the real story still matters.

<div class="embed"><iframe src="https://www.youtube-nocookie.com/embed/xqqtEsQde-k" title="Did AI break RSA encryption?" loading="lazy" allowfullscreen allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe></div>

## How the Rumor Spread

The timeline is a security lesson by itself:

- **Before publishing,** Anthropic shared its results privately with a group of cryptographers for review. That's responsible disclosure, and it's the right move.
- **November 25:** Scott Aaronson, a well-known quantum computing researcher, wrote that he was virtually certain, from multiple reliable sources, that AI labs were sitting on one or more "bombshells" in cryptography. No details.
- **Over the weekend:** that vague hint turned into a specific claim: an AI lab had cracked RSA-2048. Elon Musk replied that he'd heard it from a few people, and the story took off. Markets reacted.
- **Monday night:** Anthropic published four papers. The topic was lattice cryptography, not RSA.

Here's what I want security leaders to notice. Nobody had seen the research. The specific detail, "RSA-2048," was invented somewhere along the way, and it spread because it was scary and specific.

That's exactly how a bad day starts at your company. Your board sees the headline before you've read the paper. Your job is to be the person who already knows what's real.

## Why People Believed It

To be fair, the rumor didn't come from nowhere. In September, AI-assisted teams set back-to-back public factoring records: RSA-260 (862 bits) with Cognition's Devin, then RSA-896 (896 bits) with Claude, running classical factoring software on GPUs.

That's real progress. But those records used AI to port and run an old algorithm, the general number field sieve, on lots of hardware. They didn't find a new way to break RSA. And RSA-2048 is a vastly bigger target: one analysis put it at roughly 35 billion times the work of RSA-896.

## Cryptography in Plain English: Three Families

**1. Symmetric encryption (like AES).** Both sides share the same secret key. It's fast, and it encrypts the actual data. Quantum computers weaken it somewhat, but doubling the key size handles that. AES-256 is fine.

**2. Public-key cryptography (like RSA and elliptic curves).** This is how strangers on the internet agree on a key, and how we sign things: certificates, software updates, code. RSA works because multiplying two huge primes is easy, but splitting the result back into those primes is brutally hard. On a normal computer, factoring an RSA-2048 key would take longer than the age of the universe.

But in 1994, mathematician Peter Shor showed that a big enough quantum computer could factor those numbers quickly. The same goes for elliptic curves. **The threat to RSA was never AI. It's quantum.**

How big is big enough? Today's quantum chips have on the order of a hundred qubits. A well-known 2025 estimate by Craig Gidney put breaking RSA-2048 at under a million noisy qubits, and a 2026 preprint claims it could be done with fewer than 100,000 physical qubits using error-correcting codes that are very hard to engineer. We are not there yet. But the estimate keeps dropping.

**3. Post-quantum cryptography.** New math designed to survive quantum computers. In 2024, the US finalized standards called **ML-KEM** (for agreeing on keys) and **ML-DSA** (for signatures). Both are built on lattices.

Picture a giant grid of points in hundreds of dimensions. Finding the point closest to a random spot in that grid is incredibly hard, even for a quantum computer. That's the lattice problem, and the entire post-quantum migration is betting on it.

Remember that, because that's exactly what Anthropic's research was about.

## What Anthropic Actually Published

Four theoretical papers on lattice cryptography. Anthropic says the work was done using Claude models, including unreleased ones.

The headline paper describes a new quantum algorithm that attacks the math behind ML-KEM and ML-DSA faster than previously known methods. That sounds terrifying, but here's the catch: it's only faster at key sizes far larger than anything we actually use. In Anthropic's words, for real-world key sizes the method is still dramatically slower than the attacks we already knew about. And it still needs a large quantum computer that doesn't exist yet.

The other three papers actually made a different, less structured kind of lattice look sturdier.

## So Is This Nothing?

No. Anthropic said the results lower its long-term confidence in **structured** lattices, and those are the exact lattices behind ML-KEM and ML-DSA: the standards the whole world is migrating to right now.

That's not a break. It's a crack in confidence. Attacks only get better over time, and reviewers said they expect this one to improve too. One cryptography professor quoted in the coverage made the uncomfortable point: if lattice cryptography ever fails, there's no obvious replacement ready today.

There's a second story here that matters more than any single paper: **an AI model just produced new cryptanalysis research that serious cryptographers took seriously.** Six months ago, that wasn't happening. The tools that help defenders find weaknesses help attackers too, and that timeline just got shorter.

## 7 Moves for Security Leaders

If you're a CISO, a security leader, or the engineer who's about to get the ticket, here's what I'd actually do.

1. **Don't panic, and don't pause.** The worst reaction to this news is "lattices might be weak, let's wait." The reviewers were clear: keep migrating. Waiting leaves you on RSA and elliptic curves, which a quantum computer breaks with far fewer resources than this new attack needs.
2. **Know your deadlines.** NIST's transition plan deprecates quantum-vulnerable algorithms like RSA after 2030 and disallows them after 2035. That's not far away for systems with 10-year life cycles. Put those dates in your roadmap and in front of your board.
3. **Think "harvest now, decrypt later."** Attackers can record your encrypted traffic today and decrypt it when a quantum computer shows up. Ask one question: what data do you have that still needs to be secret in 10 years? Health records, M&A, government data, long-term customer data. That data is already at risk.
4. **Build a crypto inventory.** You can't migrate what you can't find. Where do you use RSA and elliptic curves? TLS, VPN, certificates, code signing, SSH, hardware, vendor products. Most companies have never mapped this. Start now.
5. **Go hybrid.** Combine a classical algorithm with a post-quantum one, so an attacker has to break both: different math, two locks. A lot of browser traffic already does this. Use the highest security level each system supports.
6. **Build crypto agility.** Even the new standards might need to change one day. Design systems so swapping an algorithm is a config change, not a two-year project.
7. **Put it in your vendor questions.** Ask every critical vendor: What's your post-quantum roadmap? Do you support hybrid key exchange? How fast can you swap algorithms? And if a vendor tells you RSA-2048 is already secretly broken and only their product can save you, walk away. Every public claim like that has been wrong so far.

**Bonus for my fellow CISOs:** write a one-page brief for your executives this week. What happened, what it means, and what you're doing about it. When the next rumor hits, you want them calling you, not reacting to a headline.

## The Bottom Line

Did AI break encryption? No. RSA-2048 is still standing, and the new post-quantum standards are still the best we have.

But two things changed this week. AI is now doing real cryptography research, and confidence in the locks we're moving to took a small hit. The right response is the same as before, just with less time: **inventory, hybrid, agility. Start now.**

## See How AI Systems Get Attacked Today

Quantum is a 10-year problem. AI attacks are happening now.

🛡️ **Free: the LLM Security Cheat Sheet.** The prompt-injection and AI-agent attacks every defender should know, on one page: [Get it here](https://www.lufsec.com/products/digital_downloads/llm-security-cheat-sheet?utm_source=blog&utm_medium=post&utm_campaign=ai-security&utm_content=ai-rsa-rumor)

👉 Ready to get hands-on? [Browse LufSec courses](https://www.lufsec.com/courses/?utm_source=blog&utm_medium=post&utm_campaign=ai-security&utm_content=ai-rsa-rumor)

Has your company started a post-quantum inventory yet? Tell me in the [YouTube comments](https://youtu.be/xqqtEsQde-k). I read every one.
