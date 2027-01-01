---
type: OKF-Rule
title: Ingredient without a description
description: Every ingredient has a description.
tags: [rules, ingredients]
x-okf-rule:
  severity: warning
  for:
    type: Ingredient
  require:
    - field: description
generated: { by: claude-code/2.1.358, at: "2027-01-01T17:00:00Z" }
---

# Why

The description stands below the title in every list and in the results of a search. Without it a reader sees a bare name.

# How to repair it

Write one sentence that says what the ingredient is and what it is good for.
