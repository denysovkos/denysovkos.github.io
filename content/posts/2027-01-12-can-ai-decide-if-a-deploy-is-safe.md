---
title: Can AI decide if a deploy is safe?
seoTitle: Can AI decide if a deploy is safe? A release view
description: AI can score the risk of a release, but it should not approve one alone. What signals help, where scoring fails, and why a human stays in the loop.
slug: can-ai-decide-if-a-deploy-is-safe
date: 2027-01-12
tags: Release engineering, AI, Point of view
keywords: AI deploy risk score, AI release safety, deployment risk scoring, canary analysis, release engineering, change failure rate
ogTitle: Can AI decide if a deploy is safe?
ogKicker: A score is not a decision
---

My short answer is no. My longer answer is that AI can help a lot, if you give it the right job.

I work on release engineering. Part of my work is to replace big releases with small, frequent deploys, and risk scoring is one idea we use along the way. I will keep this post general. No company names and no internal details. This is what I think, and I may be wrong on some points.

## What "safe" means

A deploy is safe when it does not hurt users and you can undo it fast. Both parts matter. The second part gets less attention than it deserves.

So the question has two halves. Will this change break something? And if it does, how bad and how long? A model can say something about the first half. The second half depends on your rollback, your flags and your on-call team. A score does not know any of that unless you tell it.

## Signals that help

Some inputs are cheap and honest. I would start with these.

The size of the change is the first one. A diff of ten lines and a diff of two thousand lines are not the same risk. Next come the files touched. A change to a database migration or to the auth code is different from a change to a copy file. The history of those files matters too. Some parts of a codebase break more often than others, and the git log shows it.

Test results and the time of day add a little. So does the author's recent work in that area, but be careful here. A score that judges people is a bad idea. People will learn to game it.

A model that reads the diff and the ticket can add one more thing. It can say "this change looks small, but it touches the retry logic". That is useful as a hint for a reviewer. I would not use it as a verdict.

## Where scoring fails

First, the data is thin. Most deploys succeed. The failures are rare, and each one is strange in its own way. A model learns the usual cases well and the rare cases badly. The rare cases are the ones that wake you up at night.

Second, the score can be confident and wrong. A number like 0.12 looks precise. It is not. If the team starts to trust the number more than their own eyes, the number becomes a risk.

Third, people adapt. If a high score blocks a release, engineers split their change into pieces that each score low. The total risk stays the same. I think this one is the most likely failure in real teams. I have not measured it. It is a worry, not a result.

The 2024 [DORA report](https://cloud.google.com/blog/products/devops-sre/announcing-the-2024-dora-report) from Google looked at AI adoption in software teams. It estimated that more AI use went together with a drop in delivery stability. The authors link this to larger changes. These numbers come from a survey, so they show an association and not a cause. Still, it fits what I would expect. If AI writes more code, more code arrives per deploy, and the review gets harder.

## Measure the release, and not just the diff

A score before the deploy is a guess. What happens after the deploy is a fact.

Google describes this well in the SRE workbook chapter on [canarying releases](https://sre.google/workbook/canarying-releases/). You send a small part of the traffic to the new version. Then you check if the new version is healthy, and you compare it to the old one. A good canary catches bad releases with high confidence and does not flag good ones by mistake.

The Google and Waze article on [canary analysis](https://cloud.google.com/blog/products/devops-sre/canary-analysis-lessons-learned-and-best-practices-from-google-and-waze) has a point I agree with. Use several metrics, not one, and choose them to show different parts of the health of the service. The hard part is to tune them.

This is where I think AI is strongest. A person cannot watch fifty graphs after every deploy. A model can compare the canary to the baseline. It can say "the error rate is the same, but the latency of one endpoint went up". That saves a person from staring at a dashboard. The person still decides.

<!-- AUTHOR: add one real moment where a risk score, a canary or an alert helped or misled the team (no company name, no people names). -->

## Where the human stays

I use a simple split. The machine collects facts and gives a recommendation. A human owns the decision, and the rollback is always one step.

Take a small fix in a well-tested service, behind a flag. The machine can go ahead without a person reading anything.

For a change in a dangerous area, a person must look at it. The machine can pick which changes need that look. This is the best use of a score, in my opinion. It does not say "yes" or "no". It says "look here first".

I also want the reason, and not just the number. A score that cannot explain itself is hard to trust, and harder to fix when it is wrong. "High risk: touches the payment retry code, no test changed" is something a reviewer can act on.

One more rule. Review the score itself. Once a month, look at the releases that the model called safe and that failed, and the ones it called risky and that went fine. If nobody checks, the model drifts, and nobody notices.

## The boring answer

I think the future here is not an AI that approves deploys. It is a pipeline where small changes go out all the time, each with a fast check and a fast undo. AI helps to spot the odd change and to read the signals after the deploy. I wrote about the same idea in [Boring deploys are the goal](/blog/boring-deploys-are-the-goal/). A good release is a non-event, with or without a model.

Do you use a risk score in your team? Does it change what people do? [Tell me](/#contact).
