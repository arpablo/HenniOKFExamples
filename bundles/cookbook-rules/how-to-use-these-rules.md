---
type: Guide
title: How to use these rules
description: Sharing the rules in a library, checking a bundle without a viewer, and writing a rule of your own.
tags: [rules, guide]
generated: { by: claude-code/2.1.358, at: "2027-01-01T17:00:00Z" }
---

# In a library

A rule counts for the bundle its page is in. To let these rules count for My Cookbook, an admin of the OKF Viewer shares them.

1. Add this bundle and My Cookbook to the library.
2. Open the settings, then the tile **Rules**.
3. Choose Cookbook Rules under **Rules for all bundles** and save.

The findings of My Cookbook now show what the rules find. They also count for every other bundle with recipes or ingredients. Leave a bundle out on the same page if they do not fit it.

# Without a viewer

The repository of the viewer has a command that checks a bundle. It takes the rules from another bundle with `--rules`.

```bash
npm run check-bundle -- <path>/my-cookbook --rules <path>/cookbook-rules
```

# What to expect

My Cookbook keeps four of the five rules. The fifth, [Recipe nobody has checked](rules/recipe-nobody-has-checked.md), finds all 20 recipes, because no person has cooked them yet.

# A rule of your own

Copy a page from [Rules](rules/index.md) and change its front matter.

| Key | What you write there |
| --- | --- |
| `title` | what is wrong with a page that breaks the rule |
| `description` | what a good page has |
| `severity` | `error`, `warning` or `info` |
| `for` | which pages the rule is about, by `type`, `tag` or `folder` |
| `require` | what they need, a `field` or a link to a type with `links-to` |

Say in the text why the rule is there. Somebody who meets the finding wants to know what to do.
