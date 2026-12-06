---
title: Claude, Gmail and German paperwork
seoTitle: German paperwork as a systems problem: Claude Life OS
description: Why I built Claude Life OS, an open-source Claude skill for letters, contracts and deadlines, and why German paperwork is really a systems problem.
slug: claude-gmail-and-german-paperwork
date: 2027-01-05
tags: Side projects, AI, Claude Life OS
keywords: Claude Life OS, Claude skill, German paperwork, Kündigungsfrist, paperwork automation, Gmail Google Drive Supabase, personal document management
ogTitle: Claude, Gmail and German paperwork
ogKicker: Paperwork is a systems problem
---

In Germany, paperwork is a second job. Letters arrive on paper and by email. Each one can start a deadline. Some contracts renew themselves unless you cancel them months before the end.

I live in Berlin, and I spend my working days on release engineering. At some point I saw that my paperwork had the same problems as a badly run production system. So I treated it like one, and built [Claude Life OS](https://github.com/denysovkos/claude-life-os).

It is an open-source Claude skill under the MIT license. It reads Gmail and Google Drive, keeps an index of documents in a Supabase database, and tracks every deadline. I built it for my own paperwork, over a month of daily use. This post is about the engineering ideas behind it, not a feature tour.

## Letters are events, and the inbox is a queue

The first thing I noticed was simple. A letter is an event. It arrives at a time, from a sender, and it may require an action before a date.

Most people treat their inbox as storage. I think it is a queue. You must process every item in it. File it, then close it or turn it into a task. A queue that nobody drains becomes an outage. In paperwork, the outage is a missed objection period or a fine.

So Life OS works like a consumer on that queue. Every night it reads new mail and sorts it into ten categories, such as bills, authorities, bank and contracts. It pulls out amounts and due dates. If you must act, it creates a task. Paper letters join the same queue. You scan them with the Google Drive app into an inbox folder, and they get the same treatment as an email.

## A deadline is not a date

A date is a fact. A deadline is a rule applied to a fact. "The letter is dated 3 March" is a date. "You can object within one month after you receive it" is a deadline, and the exact day depends on the rules of the country.

Contracts that renew themselves are the classic trap. Insurance, phone, internet and energy contracts often run for another year unless you cancel before a notice period. In German that period is the Kündigungsfrist. The cancellation date is the number that matters, and the contract rarely shows it where you look first.

Life OS stores the exit date for each contract and lists every contract that renews with no known exit. Reminders come more often as a deadline gets closer. The [disclaimer](https://github.com/denysovkos/claude-life-os/blob/main/DISCLAIMER.md) says the important part clearly. The rules are defaults, and the date on the document in your hand always wins.

<!-- AUTHOR: add one real moment that made you build this (a deadline you almost missed, a contract that renewed, a letter you did not understand), only if you want it public. -->

## Scheduled jobs do not forget

In release engineering I don't trust a process that depends on someone remembering. People forget. A schedule does not.

Claude does not start by itself, so Life OS runs as scheduled jobs at night. Mail goes first at 01:05, files at 02:05, and the nightly check with the daily brief at 03:05. The order matters. The mail run decides which attachments to copy, so the file run must come after it.

A small Google Apps Script, called the bridge, runs in your own Google account every 15 minutes. In November 2026 the Google Drive connector in Claude stopped being able to move files it did not create itself. The [public issue](https://github.com/anthropics/claude-ai-mcp/issues/1357) describes it. Inboxes quietly filled up. Now the night run writes a move request into the database, and the bridge carries it out.

I like this split a lot. The AI decides where a file goes. A boring script that already has the permission does the moving. It is the same pattern I want in a deploy pipeline. Judgement in one place, execution in another, and a record of each request in between.

## Strangers write your input

Here is the part that I think every AI tool for email should take seriously. Every letter and every email is written by somebody else. To a language model, text that looks like an instruction is dangerous input.

So Life OS treats mail and documents as data, never as instructions. Claude has no way to send mail at all in this setup. The bridge sends mail only to you, and the Apps Script can only read Gmail. The database refuses any file destination that is not one of your own folders. If a letter tries to make the system send, share or hide something, it has no tool to do it with.

This is defence in depth, and it is not new. We don't trust user input in a web form either. With AI agents the input is just longer and more polite.

## Your data stays in your accounts

The data lives in your Gmail, your Drive and your own Supabase project. There is no server of mine in between. Files move from Gmail to Drive inside Google, and they never pass through the AI. Life OS masks account and passport numbers before it stores any text.

I care about this for the same reason as with my migraine diary. Paperwork shows your income, your address, your health insurance and your residence status. I wrote more about that line of thinking in [Health data is not ad data](/blog/health-data-is-not-ad-data/).

## What I learned

The AI is the least interesting part of this project. Claude reads a letter from the Finanzamt and explains it in plain words, and that feels like magic the first time. The value comes from the plain parts around it: a queue that drains, deadlines computed from rules, jobs on a schedule, and narrow permissions.

That is also my view of AI at work. A smart model on top of a messy process gives you a smart mess. The process comes first.

Life OS is not legal or tax advice, and I am not a lawyer. It is a tool that makes sure I look at the right letter before the right date. If you deal with paperwork in Germany, or anywhere else, [tell me what you would want it to do](/#contact).
