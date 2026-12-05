---
title: Blameless incident reviews: find causes, not people
seoTitle: Blameless incident reviews: find causes, not people
description: How to run a blameless incident review: the questions that work, the ones that don't, and how to turn lessons into changes that people really finish.
slug: blameless-incident-reviews-find-causes-not-people
date: 2026-12-29
tags: Incident reviews, Engineering, Release engineering
keywords: blameless incident review, blameless postmortem, incident review questions, how to run a postmortem, just culture, release engineering
ogTitle: Blameless incident reviews
ogKicker: Find causes, not people
---

Every incident has a person near the start of the timeline. Someone ran the command, merged the change or clicked the button. The fastest way to close the review is to write that person's name next to the word "cause".

I think this is the worst thing a team can do after an outage. It feels like progress. It teaches nothing.

## Why the name is the wrong answer

Say an engineer ran a bad migration. If the review stops there, the fix is "be more careful". Nobody can test that fix. It also does not stop the next engineer from running the same migration.

A better question is why the system let one command do so much damage. Maybe the staging data was too small to show the problem. Maybe no check looked at the lock time. Maybe the runbook was old.

These causes are about the system, so you can change them. A person who is afraid of blame will do something else instead. They will hide the mistake, skip the report or delay the fix. Then you lose the facts, and the facts are the only thing a review gives you.

This idea is not new. The Google SRE book has a whole chapter on [postmortem culture](https://sre.google/sre-book/postmortem-culture/). It says a blameless postmortem assumes that everyone acted with good intent, using the information they had. Etsy wrote about the same idea in its post on [blameless postmortems and a just culture](https://www.etsy.com/codeascraft/blameless-postmortems/). Both are short and worth reading.

## Blameless does not mean nobody is responsible

Some managers worry about this. They hear "blameless" and think "no consequences". I don't read it that way.

People still own the follow-up work. People still explain what they did and why. The difference is the question. "Why did you do that?" sounds like a trial. "What did you see at that moment?" sounds like a witness who wants to help.

One more point. If someone ignores the same safe rule again and again, that is a different conversation, and it is not an incident review. Keep the two apart.

## The questions I use

I run the review as a conversation, not as a presentation. I write the questions on the first slide and keep them short. These are the ones that work best for me:

- What did we know at each step, and where did we learn it?
- What did the dashboards and alerts show at that time?
- What made this action look reasonable when we took it?
- Where did we get lucky?
- Which part of the process helped us the most?

The third question does most of the work. If an action looked reasonable to a smart person, then the system made the wrong choice look right. That is the thing to fix.

The fourth question is the one people skip. A bad outage that ended fast because one person happened to be awake is a warning. Luck is not a plan.

I avoid "why" questions about people. "Why didn't you check the logs?" gets a defence. "What would have shown us the problem earlier?" gets an idea.

## How I run the hour

I keep the same shape every time. It is dull on purpose.

1. Write the timeline first, before the meeting. Use timestamps from chat, alerts and deploy logs. Do not use memory.
2. Read the timeline together and fix mistakes. Do not discuss causes yet.
3. Ask the questions above. Write down every contributing factor, not one root cause.
4. Pick a small number of actions. Give each one an owner and a date.
5. Share the written review with the whole team, including people who were not in the room.

I don't believe in a single "root cause". In my experience, an incident needs several conditions at once. Each one alone was harmless. Sidney Dekker makes the same point in his book [The Field Guide to Understanding Human Error](https://www.routledge.com/The-Field-Guide-to-Understanding-Human-Error/Dekker/p/book/9781472439055). I am not sure every incident fits this view, but most of the ones I have seen did.

<!-- AUTHOR: add one real incident you reviewed (no company name, no people names). What was the first "cause" the team suggested, and what did the review find instead? -->

## Make the lessons real

A review that ends with a document is a failed review. The document is not the point. The change is the point.

Here is a test. Pick one action and ask if this problem can still happen in three months. If the action says "be more careful" or "improve communication", the answer is no, because nobody can verify it. Replace it with something that a person can finish and a colleague can check.

Add an alert. Add a test. Change a default. Remove a manual step. Keep the list short.

Three actions that ship beat ten that rot in a ticket queue. I also look at the old reviews every few months. If the same kind of incident comes back, the earlier actions were too weak.

My job today is close to this topic. I work on release engineering, and blameless incident reviews are part of it. I think they are the cheapest tool a team has for getting better. You only need an hour, a timeline and a rule that nobody is on trial.

What does your team do in the first five minutes after an outage? [Tell me](/#contact).
