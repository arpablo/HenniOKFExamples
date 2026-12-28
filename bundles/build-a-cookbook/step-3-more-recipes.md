---
type: Tutorial
title: "Step 3, more recipes"
description: "Turn the first recipe into a form, fill it for every other dish, and let an AI assistant help."
tags: [recipe, template, ai, tutorial]
generated: { by: claude-code/2.1.358, at: "2026-12-28T10:43:00Z" }
---

# Copy the form

One recipe is a page. A cookbook begins when the second one looks the same. Copy this form for each new dish and replace everything between the angle brackets.

```markdown
---
type: Recipe
title: "<name of the dish>"
description: "<one sentence: what it is and what is special about it>"
tags: [<country>, <season or all-year>, <course>, <two or three words more>]
---

![<what the photo shows>](../images/recipes/<file-name>.jpg)

<Two or three sentences: where the dish comes from, and the one thing that matters.>

# At a glance

| | |
| --- | --- |
| **Origin** | <country, region> |
| **Season** | <spring, summer, autumn, winter or all year> |
| **Course** | <starter, soup, salad, main course or dessert> |
| **Serves** | <number> |
| **Preparation** | <minutes> |
| **Cooking** | <minutes> |
| **Ready in** | <minutes, with all waiting> |

# Ingredients

* <amount> [<ingredient>](../ingredients/<file-name>.md)

# Method

1. <One step, with the time and the sign that shows it is done.>

# Good to know

* <Variation, side dish, storage or a warning.>
```

When the ingredients fall into groups, give each group a heading of the second level, such as `## For the dough`. The [pizza of the finished cookbook](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/recipes/pizza-margherita.md) shows it.

# What to do for each recipe

1. Write the page in `recipes/`.
2. Write a page for each ingredient that has none yet. After about ten recipes there are few new ones, because onions, garlic and butter are there already.
3. Add a line to the `index.md` of each folder in which you made a page.

# Let an AI assistant help

This is work a coding agent such as Claude Code does well, because the pattern is clear and the files are plain text. Start it in the folder `my-cookbook` and give it your recipe, typed, copied or as a photo of a handwritten card.

```text
Read recipes/spaghetti-alla-carbonara.md and ingredients/guanciale.md in this
bundle. They are the pattern for every recipe and every ingredient.

Write the page of the recipe below in the same form. Keep the headings and
their order. Take tags from those that exist already. Link every ingredient
to its page. If a page is missing, write it. Add each new page to the
index.md of its folder.

Take amounts, times and temperatures only from the recipe below. If
something is missing there, ask me. Do not write "verified" on any page.

<the text of your recipe>
```

Read what it writes, above all the amounts and the temperatures. The rule to ask when something is missing matters, because an assistant otherwise fills a gap with something that only sounds right.

The bundle [Skills for OKF bundles](https://github.com/arpablo/HenniOKFExamples/tree/main/bundles/okf-review-skills) has a skill that teaches an agent the rules of OKF.

# Say who wrote it

A page can carry who made it and who checked it. Both belong into the front matter.

```yaml
generated: { by: claude-code/2.1.358, at: "2026-12-28T10:30:00Z" }
verified:
  - { by: "human:<your name>", at: "2026-12-30T19:00:00Z" }
```

`generated` names the author or the tool. `verified` comes later, when somebody has really cooked the dish. The viewer shows a badge for it, and your guests know which recipes have been tried. The recipes of the finished cookbook were written by an AI assistant and carry only the first line.

With a few recipes in the book, you need ways to find them. That is [step 4](step-4-maps.md).
