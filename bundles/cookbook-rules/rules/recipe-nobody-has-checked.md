---
type: OKF-Rule
title: Recipe nobody has checked
description: A person has cooked the recipe and says so under verified.
tags: [rules, review]
x-okf-rule:
  severity: info
  for:
    type: Recipe
  require:
    - field: verified.by
generated: { by: claude-code/2.1.358, at: "2027-01-01T17:00:00Z" }
---

# Why

The recipes of My Cookbook were written by an AI. They read well, but nobody has cooked them yet. The finding stays until somebody has, so this rule shows what is left to do.

# How to repair it

Cook the recipe, correct what was wrong, and add your name with the time.

```yaml
verified:
  - { by: "human:<your-name>", at: "2027-01-10T19:00:00Z" }
```
