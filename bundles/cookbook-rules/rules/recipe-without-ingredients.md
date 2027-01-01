---
type: OKF-Rule
title: Recipe without linked ingredients
description: Every recipe links to the page of at least one ingredient.
tags: [rules, ingredients]
x-okf-rule:
  severity: warning
  for:
    type: Recipe
  require:
    - links-to: Ingredient
generated: { by: claude-code/2.1.358, at: "2027-01-01T17:00:00Z" }
---

# Why

My Cookbook has a page for every ingredient, and that page lists the recipes that use it. The list works through links. A recipe without one is missing there, and a reader with a bunch of basil will not find it.

# How to repair it

Link each ingredient in the list of the recipe to its page.

```markdown
* 200 g [asparagus](../ingredients/asparagus.md)
```
