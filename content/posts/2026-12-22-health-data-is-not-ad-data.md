---
title: Health data is not ad data
seoTitle: Health data is not ad data: privacy-first health apps
description: Why a migraine diary must be privacy-first, what that means in plain words, and the questions to ask before you trust any health app with your data.
slug: health-data-is-not-ad-data
date: 2026-12-22
tags: Privacy, Health tech, Migraine.Club
keywords: health app privacy, privacy-first health app, migraine diary privacy, health data advertising, GDPR health data, Migraine.Club
ogTitle: Health data is not ad data
ogKicker: Why a health diary must be privacy-first
---

A migraine diary entry is small. A date, a time, how bad the pain was, what you took. It looks harmless. It is one of the most personal things you can type into a phone.

I build [Migraine.Club](https://www.migraine.club), a migraine diary. I decided on day one that it would be privacy-first. This post explains why I think every health app should start there, and what "privacy-first" means without the marketing.

This is not medical advice. Talk to your doctor. It is not legal advice either. I am an engineer, not a lawyer.

## One entry, two apps

Here is a made-up example. On a Tuesday at 6:40 in the morning, you log an attack. Pain 8 of 10. You took a tablet and stayed home from work.

Now imagine two apps that store this entry.

The first app earns money from ads. It has a few tracking tools inside it, because that is how ad-funded apps measure their marketing. Each tool reports events such as "user opened the app" or "user logged an attack". The event goes out with a device ID, and sometimes with an email address.

The second app earns money from its users, or from nobody yet. It has no reason to send that event anywhere. The entry goes to the place that shows it back to you, and to your doctor if you ask.

The two apps can look the same on the screen. The difference is in a file of code that you never see.

## Why this is not paranoia

This risk is real, and there are public cases.

In 2023 the US Federal Trade Commission took action against GoodRx, a service for medicine prices. The [FTC complaint](https://www.ftc.gov/system/files/ftc_gov/pdf/goodrx_complaint_for_permanent_injunction_civil_penalties_and_other_relief.pdf) says that the company shared health information with advertising platforms, after it promised not to. GoodRx agreed to a civil penalty of $1.5 million and did not admit wrongdoing.

In the same year, the FTC [finalised an order against BetterHelp](https://www.ftc.gov/news-events/news/press-releases/2023/07/ftc-gives-final-approval-order-banning-betterhelp-sharing-sensitive-health-data-advertising), an online therapy service. The FTC said that the company shared data from health questionnaires with advertisers. The order includes $7.8 million for refunds and a ban on sharing health data for advertising.

I don't think the people at these companies woke up and decided to sell secrets. I think the leaks came from normal marketing tools, added one by one, with nobody asking what each tool sees. That is the part that worries me. It is an easy mistake.

## In Europe, the law already agrees

I live and work in Berlin, so I care about the European rules too. The [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) puts health data in a special group. Article 9 says that, in general, nobody may process it. Then it lists narrow exceptions, such as explicit consent for a clear purpose.

In plain words, health data is not like your shoe size. The law treats it as a special risk. I think product teams should do the same, also outside Europe, also when nobody checks.

## What privacy-first means to me

"Privacy-first" is easy to write on a landing page. Here is what I think it must mean in the product.

First, the app collects only what the feature needs. A migraine diary needs dates, pain and medicine. It does not need your contacts or your location in the background.

Second, no third party sees health events. If you need numbers about how people use the app, count them without health details and without a personal ID. "Someone opened the app" is enough. "This person logged a level 8 attack" is not something a marketing tool needs to know.

Third, the user decides who sees the data. A doctor summary is useful because the person chooses to show it. Sharing is an action that the user takes, not a default.

Fourth, the user can leave. Export your data, delete your account, and the data really goes away.

None of this is hard engineering. It is a decision that you make early. In my first post I wrote that [privacy is one of the decisions I don't give to the AI](/blog/building-a-side-project-with-ai/). It is also a decision I don't give to the marketing plan.

<!-- AUTHOR: add one or two concrete privacy decisions you made in Migraine.Club (for example what you chose not to collect, or which analytics you refused), only if you want them public. -->

## Questions to ask any health app

You don't need to read source code to protect yourself. Ask these questions before you trust an app with your health:

- How does the app earn money? If the answer is ads, be careful.
- Does the privacy policy name the companies that receive your data?
- Can you use the app without an account linked to social media?
- Can you export your data and delete your account?
- Does the app ask for permissions that its features do not need?

If an answer is vague, that is an answer too.

I think a person on their worst day should not also worry about who reads their diary. That is the bar I set for Migraine.Club, and I am happy if you check me against it. Do you use a health app that does this well? [Tell me](/#contact).
