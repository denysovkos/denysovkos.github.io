---
title: Designing an app for people on their worst day
seoTitle: Design for the worst day: a migraine app UX guide
description: How to design a health app for someone in pain: dim screens, one-tap actions, no forms and calm motion. Practical rules and one small CSS example.
slug: designing-an-app-for-people-on-their-worst-day
date: 2027-01-19
tags: Health tech, UX, Migraine.Club
keywords: migraine app design, dim mode, accessible health app, light sensitivity UX, one-tap logging, prefers-reduced-motion, Migraine.Club
ogTitle: Designing for the worst day
ogKicker: UX for people in pain
---

Most teams design apps for a user who feels fine. They sit at a desk, the room is bright, and they have time. A migraine app gets used in the opposite situation.

The person may be lying in a dark room. Light hurts. Noise hurts. Thinking hurts. They have one hand free and maybe ten seconds of attention. If the app asks for more than that, they close it, and the diary has a gap.

I build [Migraine.Club](https://www.migraine.club), and this is the design problem I think about most. This post is a practical guide. It works for any app that people use when they feel bad, not just for migraine.

This is not medical advice. Talk to your doctor.

## Start with the symptoms, not the screens

Before you draw a screen, read how doctors describe the condition. The [International Classification of Headache Disorders](https://ichd-3.org/1-migraine/1-1-migraine-without-aura/) lists the criteria for migraine without aura. Two of them matter a lot for design. During an attack, many people have nausea, or they become sensitive to light and to sound. Routine physical activity often makes the pain worse.

Translate each symptom into a design rule. Light sensitivity means a bright white screen is hostile. Sound sensitivity means the app is silent by default. Pain that gets worse with activity means fewer steps, fewer taps and no scrolling.

I like this method because it removes taste from the discussion. "I prefer a dark theme" is an opinion. "The user may be sensitive to light" is a requirement.

## Make dim the default during an attack

Migraine.Club has a dim mode for bad days. I think every health app for a condition with light sensitivity needs one. A dark theme alone is not enough, because many dark themes still use pure white text and bright accent colours.

Dim means low contrast that is still readable, warm colours, and no large bright areas. Respect the system setting first. If the phone is already in dark mode, start dark.

Here is a small example of the idea in CSS. It is a generic sketch, not the code of my app.

```css
:root {
  --bg: #fafaf7;
  --text: #1d1d1b;
  --accent: #c2410c;
}

/* Follow the system setting. */
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #121212;
    --text: #c9c4bb;
    --accent: #b45309;
  }
}

/* A manual "dim" switch for bad days, even darker and warmer. */
:root[data-mode="dim"] {
  --bg: #0b0a09;
  --text: #9c968c;
  --accent: #8a4a12;
}

body {
  background: var(--bg);
  color: var(--text);
}
```

The [prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme) media query reads the dark mode setting of the system. The manual switch matters too. On a bad day, people should not need to find the system settings.

Check the contrast of the dim colours. Dim must still be readable. A diary that nobody can read is worse than a bright one.

## One tap beats a perfect form

The feature I care about most in Migraine.Club is the one-tap attack log. The idea is simple. One tap now, the details later.

I think many health apps get this wrong. They want complete data, so they show a form with pain level, location, triggers, medicine and notes. In theory, the data is richer. In practice, a person in pain fills in nothing.

So split the work into two moments. During the attack, ask for one action. After the attack, when the person feels better, ask for the details. Incomplete data with the right time is more useful than perfect data that never arrives.

Make the one tap easy to hit. The [WCAG 2.2 rule for target size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) sets a minimum of 24 by 24 CSS pixels. For the main button on a bad-day screen, I would go much bigger. The person may use the wrong hand, in the dark, with their eyes half closed.

## Calm motion, no surprises

Animations that look elegant on a good day can feel aggressive on a bad one. Sliding panels, bouncing buttons and confetti after a log entry all ask for attention.

Use as little motion as possible, and respect the system setting. The [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) media query tells you when a user asked the system for less movement. Turn animations off when it is set.

The same rule applies to notifications and sound. A health app should not buzz or play a sound unless the person asked for it. A reminder to log a headache that arrives with a loud sound during a headache is a design failure.

## Be honest about what the data shows

There is one more part of the worst day. It is the day after, when the person reads what the app says about them.

Migraine.Club shows honest confidence labels on its summaries. The label says how sure the summary is. I think this is a design decision as much as a data decision. A person who feels bad does not need false precision. They need to know what the numbers can and cannot say before they show them to a doctor.

<!-- AUTHOR: add one real design decision from Migraine.Club that came from a bad day (yours or a user's), only if you want it public. -->

## A short checklist

Before you ship a screen in a health app, check it against the worst day:

- Can a person use it in a dark room, with light sensitivity?
- Can they do the main action with one tap and one hand?
- Does it work with the sound off and with reduced motion?
- Can they add the details later, instead of now?
- Does the app say clearly when the data is incomplete?

If you design for the worst day, the good days are easy. If you build something for people who feel bad, [tell me what you learned](/#contact). I collect these lessons.
