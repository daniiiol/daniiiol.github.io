+++
authors = ["Dan"]
title = "10.6%. Is that good or bad?"
date = "2026-12-23"
description = "Five of 47 Swiss organisations hit by a recent wave of cyberattacks run a publicly documented Bug Bounty programme. That number alone says less about Bug Bounty effectiveness than it seems to, and raises the harder question of how we would even measure that."
images = [
    "/images/posts/2026-bugbounty-adoption-swiss-cyberattacks-social.png"
]
tags = [
    "security",
    "bug bounty",
    "cyber resilience",
    "switzerland",
]
categories = [
    "Security",
    "Bug Bounty",
]
series = ["Secure-by-default"]
+++

![10.6%. Is that good or bad? - Cover Image](/images/posts/2026-bugbounty-adoption-swiss-cyberattacks-cover.png)

I've written before about why I believe in Bug Bounty and why AI is quietly reshaping how fast vulnerabilities get found in the first place.[^1] Lately, though, a much simpler question has been nagging me: does any of this actually work?

Over the past two months, Switzerland has experienced a significant wave of cyberattacks.

I looked at **47** publicly reported affected organisations and brands between October 23 and December 23, and tried to establish whether they operate a Bug Bounty programme.[^2]

I could identify **five** with publicly documented programmes.[^3]

**10.6%.**

My initial reaction? That's remarkably low. My second reaction? I have absolutely no idea whether it is.

And I think that's the more interesting story.

## The missing denominator

Let's assume three hypothetical scenarios:

| Bug Bounty adoption among comparable Swiss organisations | Bug Bounty adoption among the affected organisations | Observation |
| --- | --- | --- |
| 2% | 10.6% | Overrepresented |
| 10.6% | 10.6% | Proportionally represented |
| 25% | 10.6% | Underrepresented |

Same observation. Three very different interpretations.

Without knowing how widespread Bug Bounty actually is among comparable Swiss organisations, the number tells us surprisingly little about its effectiveness.

## Are secure organisations worse at hiding their insecurity?

Let's take two fictional companies.

**Company A** runs a Bug Bounty programme, has an established vulnerability management process, actively detects and investigates suspicious activity, and discloses relevant security incidents when they happen.

**Company B** has no established external vulnerability reporting process, limited detection capabilities, and is probably unaware of some of the attacks that actually succeeded against it.

In publicly available statistics, Company A might actually look worse than Company B. The difference isn't how secure each company is, it's how much each one actually knows about its own insecurity.

This creates an uncomfortable measurement problem. Improvements in security visibility can, at least initially, produce worse-looking security metrics. More findings and more reports don't necessarily mean an organisation has become less secure. They can just as easily mean the opposite: that it has gotten better at noticing, admitting, and fixing the problems that were always there.

## Not every attack surface is yours

Looking closer at the wave, something else stood out. A good number of the affected organisations weren't breached directly at all. They were compromised through a service provider or a business partner, somewhere further up or down their supply chain.[^4]

That's close to **a third** of the organisations I looked at.

A Bug Bounty programme, a VDP, a security.txt file: all of these are scoped to the assets an organisation actually owns and exposes. None of them reach into a vendor's infrastructure. An organisation can run the most mature programme in the country and still end up on a list like this. Its own controls might have held perfectly fine; something further up the chain simply didn't.

That doesn't make Bug Bounty less valuable, and it doesn't make the organisation any less responsible. Choosing that supplier, integrating that partner's system, granting it access in the first place: those were still its own decisions. The measurement gap is real, the 10.6% I started with measures the wrong perimeter for a meaningful share of these incidents. The accountability gap isn't. It stays exactly where it always was.

## Or maybe it was simply out of scope

There's another possibility I can't verify from the outside, and it nags at me more than the supply chain angle. Even where an organisation runs a Bug Bounty programme, the exact asset that ended up breached might never have been covered by it.

Scope decisions are rarely only technical. Some systems get excluded because there is no safe staging environment, and nobody wants external researchers testing against production. Others get excluded for a far less comfortable reason: the component is old, poorly maintained, and the organisation would rather not invite outside scrutiny of something it is quietly embarrassed about.

A well-run Bug Bounty programme says very little about the systems sitting just outside its scope. In some of these incidents, that might be exactly where the breach happened: not in the part of the attack surface the organisation chose to test, but in the part it chose to leave alone.

## What are we actually buying with Bug Bounty?

The Bug Bounty industry likes numbers.[^5] Vulnerabilities discovered, critical findings, bounties paid, active researchers, time to first valid report. All of it gets tracked, reported, and compared between programmes.

These are useful operational metrics.

But none of them directly answers the question a CISO should ultimately be asking:

> **How much less likely are we to suffer a damaging security incident because of this programme?**

A programme that discovers **200** vulnerabilities is not necessarily better than one that discovers **20**.

Perhaps those 20 were considerably more relevant. Perhaps the other 180 would never have been exploited. Perhaps the organisation with fewer findings simply has a smaller attack surface.

We are measuring something that is relatively easy to count and using it as a proxy for something that is considerably harder to understand: _Risk reduction_.

## The counterfactual problem

A successful cyberattack becomes a news article. A successful Bug Bounty report that prevents a future cyberattack usually becomes a closed ticket. The attack that never happened doesn't appear in any incident database.

This makes prevention inherently difficult to measure. We cannot simply count vulnerabilities, multiply them by an average breach cost and declare the result a return on investment.

But we could start asking better questions. How frequently do incidents involve vulnerability classes previously reported through Bug Bounty? Are systems covered by continuous security testing compromised less frequently than comparable systems outside that coverage? Do recurring vulnerability classes decrease over the lifetime of a programme? Does an organisation's ability to withstand real attacks actually improve?

Those would be interesting numbers.

## Final thoughts

_I believe in Bug Bounty_. But believing in a security practice should not exempt it from critical evaluation.

The recent wave of cyberattacks in Switzerland provides an opportunity to ask questions that go beyond whether organisations should run Bug Bounty programmes.

Perhaps we should also ask how we would know if they actually work. And perhaps that question needs to go further still. A programme existing says little if the breach happened at a supplier, or inside a system that was quietly left out of scope. For a meaningful share of these incidents, no Bug Bounty programme, however mature, was ever positioned to catch it.

**47** affected organisations in two months. An interesting observation. Not yet an answer.

[^1]: See [Back on the Other Side: A Bug Bounty Perspective from 2025](/posts/2025-bug-bounty-journey/) and [Are we unlearning how to understand?](/posts/2026-bugbounty-pentesting-ctf-and-ai/) on how pentesting, bug bounty and CTFs shape different security mindsets, plus [Why I would build a purple team right now](/posts/2026-purple-teaming/) on how AI is accelerating vulnerability discovery on both sides.
[^2]: Research snapshot: December 23, 2026. The sample includes directly and indirectly affected organisations and brands. Undisclosed private programmes and programme status before each incident could not always be verified.
[^3]: cf. _University of Basel – Programme Updates_, [https://app.intigriti.com/programs/universityofbasel/universityofbaselvdp/updates](https://app.intigriti.com/programs/universityofbasel/universityofbaselvdp/updates), accessed 2026-12-23. One of the five, the University of Basel, is included based on its publicly documented programme despite its temporary suspension on December 23, 2026.
[^4]: Based on the same research sample.[^2] Roughly a third of the affected organisations were publicly reported as compromised via a third-party service provider, supplier, or business partner rather than directly. The categorisation follows how each incident was publicly described, not an independent forensic review.
[^5]: cf. _An Empirical Study of Vulnerability Rewards Programs_, Finifter, Akhawe & Wagner, USENIX Security 2013, [https://www.usenix.org/conference/usenixsecurity13/technical-sessions/presentation/finifter](https://www.usenix.org/conference/usenixsecurity13/technical-sessions/presentation/finifter), accessed 2026-12-23.