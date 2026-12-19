---
title: Feature flags are debt with interest
seoTitle: Feature flag cleanup: a simple rule for flag lifetime
description: Feature flags make releases safer, but old flags add risk and cost. A simple rule for flag lifetime, with an owner, an expiry date and a test that fails.
slug: feature-flags-are-debt-with-interest
date: 2027-01-26
tags: Release engineering, Feature flags, Shipping
keywords: feature flag cleanup, feature toggle debt, feature flag lifetime, flag expiry, release toggles, trunk-based development, Knight Capital
ogTitle: Feature flags are debt with interest
ogKicker: Add the flag. Plan the delete.
---

A feature flag is a loan. You borrow safety today, and you pay it back later by deleting the flag. If you don't pay, the interest grows.

I like flags. I work on release engineering, and flags are one of the best tools I know for small, boring deploys. This post is about the other half of the story. What happens in month six, when nobody remembers why the flag exists.

## What a flag is, and why it helps

A feature flag is an `if` in your code that you can switch without a new deploy. The new code is in production, but it is off. You turn it on for a few users, watch, and turn it on for everyone. If something breaks, you turn it off. No rollback of the whole release.

This lets you merge small changes often, even when the feature is not done. Small changes are safe changes. That is the real gain, in my opinion, and it matters more than the on-off switch.

## The interest

Every flag you keep doubles a part of your system. With one flag, the code has two paths. With ten flags, it has 1,024 combinations, and you probably tested very few of them.

That is the first cost. The second cost is people. A new engineer reads `if (flags.newCheckout)` and has to ask which path is the real one. Nobody knows. The person who added the flag left the team last spring.

The third cost is the worst. An old flag can come back and hurt you. In 2012, a trading firm called Knight Capital lost about 460 million dollars in roughly 45 minutes. The [SEC order](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf) describes what happened. The firm had reused an old flag for a new feature. One of its eight servers did not get the new code, so that server ran an old, dead function when the flag was on.

This is an extreme case, and a deploy failure was also part of it. But the lesson is simple. A flag that stays in the code can wake up years later.

## Not all flags are the same

Most of the confusion comes from mixing two kinds of flags. [Pete Hodgson's article on martinfowler.com](https://martinfowler.com/articles/feature-toggles.html) sorts them well. I will use two groups here.

The first group is release flags. They hide unfinished work, or they let you roll out a change slowly. They should live for days or weeks. When the rollout is done, the flag has no job left.

The second group is long-lived flags. A kill switch for a risky dependency is one example. A permission flag for a paid plan is another. These stay on purpose, and they are really configuration. Treat them as part of the design, with a name and an owner, and not as a temporary hack.

Most debt comes from release flags that someone forgot to delete.

## My rule: no flag without an exit

I follow one rule. A new release flag needs three things before it merges.

- An owner. One person or one team, not "everyone".
- An expiry date. A real date, usually four to six weeks away.
- A line in the pull request that says what the cleanup looks like.

The date is the important part. Without a date, "we will remove it later" means never. I am not sure the six weeks is right for every team. A team that deploys once a month needs a longer limit. Pick a number and write it down.

Then make the date hard to ignore. A comment in the code is not enough, because comments get ignored. A test that fails is better. Here is a small sketch you can run with Node.

```js
// flags.mjs
const flags = {
  newCheckout: { owner: 'payments-team', expires: '2027-03-01' },
  fastSearch: { owner: 'search-team', expires: '2027-02-15' },
}

const today = new Date().toISOString().slice(0, 10)
const expired = Object.entries(flags).filter(([, f]) => f.expires < today)

for (const [name, f] of expired) {
  console.error(`Flag ${name} expired on ${f.expires}. Owner: ${f.owner}.`)
}

process.exit(expired.length ? 1 : 0)
```

Run this in CI. When a date passes, the build fails, and the owner must either delete the flag or move the date on purpose. You can move the date, but you need a pull request and a reason. That small friction is the whole point.

I think this works better than a cleanup sprint. Sprints for cleanup get cut when a deadline comes. A failing build is harder to cut.

## Delete in the same order every time

When you remove a flag, the order matters.

1. Turn the flag on for everyone and wait until you trust it.
2. Delete the old code path, the `else` branch.
3. Delete the `if` and the flag definition.
4. Delete the flag in your flag service, so nobody can reuse the name.

Do step 4. It is the lesson from the Knight Capital story. Don't give an old name a new meaning.

Also remove the tests of the old path. Dead tests are noise, and they make the next person afraid to touch the code.

<!-- AUTHOR: add one real moment with an old flag (a flag nobody dared to delete, or a flag that caused a bug). No company name, no people names. -->

## Count your flags

One last idea. Know how many release flags you have today. If you can't answer in ten seconds, start there. A simple list with owner and date is enough, and the script above is a start.

How many flags in your code are older than three months? [Tell me your number](/#contact). I am curious how bad it is out there. I wrote about the other side of safe releases in [Boring deploys are the goal](/blog/boring-deploys-are-the-goal/).
