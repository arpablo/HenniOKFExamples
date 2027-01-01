---
type: OKF-Rule
title: Recipe without linked equipment
description: Every recipe links to the page of at least one tool.
tags: [rules, equipment]
x-okf-rule:
  severity: warning
  for:
    type: Recipe
  require:
    - links-to: Equipment
generated: { by: claude-code/2.1.358, at: "2027-01-01T17:00:00Z" }
---

# Why

A cook wants to know before the start whether the right pan is in the house. The link leads to a page that says what the tool is for and what can replace it.

# How to repair it

Name the tools in the section Equipment of the recipe and link each of them.
