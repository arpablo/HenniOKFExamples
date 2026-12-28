---
type: Guide
title: "What you build"
description: "The finished cookbook, its kinds of pages, how they link each other, and what you need."
tags: [overview, concepts]
generated: { by: claude-code/2.1.358, at: "2026-12-28T10:43:00Z" }
---

# From a recipe to a web of pages

A recipe on paper is a dead end. It says guanciale, and you have to know what that is. In a bundle the word is a link. It leads to a page that says how the ingredient tastes, where it comes from and what you can take instead. From there it goes on to every other recipe that uses it.

You build this in six steps. Each one leaves you with a bundle that works, so you can stop after any of them.

![The start page of the finished cookbook in the OKF Viewer](images/start-page.png)

# The kinds of pages

A bundle in the [Open Knowledge Format](https://okf.md) (OKF) is a folder of text files. Each file is a **concept**, a page about one thing, with a `type` that says what kind of thing it is. The cookbook needs four types.

| Type | One page for | Links to | Comes in |
| --- | --- | --- | --- |
| `Recipe` | every dish | its ingredients and its equipment | [step 1](step-1-first-recipe.md) |
| `Ingredient` | everything you buy | what replaces it | [step 2](step-2-ingredients.md) |
| `OKF-Map` | every way to sort the recipes | the recipes in its order | [step 4](step-4-maps.md) |
| `Equipment` | every tool | seldom anything | [step 5](step-5-equipment.md) |

The names of the first two and the last are free. OKF allows any word as a type. `OKF-Map` is fixed, because the OKF Viewer recognises a map by it.

# The folder at the end

```text
my-cookbook/
  index.md                          the cover
  recipes/
    index.md                        the list of recipes
    spaghetti-alla-carbonara.md
    ...
  ingredients/
    index.md
    guanciale.md
    ...
  equipment/
    index.md
    mortar-and-pestle.md
    ...
  maps/
    index.md
    recipes-by-origin.md
    recipes-by-season.md
  images/
    recipes/
    ingredients/
    equipment/
```

# One recipe here, twenty there

This guide shows everything with a single recipe, spaghetti alla carbonara. The finished bundle [My Cookbook](https://github.com/arpablo/HenniOKFExamples/tree/main/bundles/my-cookbook) has 20 recipes, 76 ingredients and 26 pages on equipment, all built the same way. Look there when you want to see how a longer recipe or another map is written.

# What you need

* A text editor. Any will do.
* A photo for each page, if you want pictures.
* The OKF Viewer to look at the result, see [step 6](step-6-check-and-share.md). You can write the files without it.

You do not have to know how to program. If you have never made a bundle, that is fine too.
