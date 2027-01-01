---
type: OKF-Rule
title: Recipe with too few tags
description: Every recipe has at least two tags.
tags: [rules, tags]
x-okf-rule:
  severity: info
  for:
    type: Recipe
  require:
    - field: tags
      min: 2
generated: { by: claude-code/2.1.358, at: "2027-01-01T17:00:00Z" }
---

# Why

Tags bring recipes together that share something, such as a season or a way of cooking. One tag alone, such as the country, says little. A second one leads a reader from one recipe to the next.

# How to repair it

Add the tag a friend would search for. Look at the tags of the other recipes first, so that no second word for the same thing appears.
