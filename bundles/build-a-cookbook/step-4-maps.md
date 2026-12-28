---
type: Tutorial
title: "Step 4, maps by origin and season"
description: "Sort the same recipes in several ways with pages of the type OKF-Map."
tags: [maps, tutorial]
generated: { by: claude-code/2.1.358, at: "2026-12-28T10:43:00Z" }
---

# Why not folders

You could put the recipes into folders such as `italy` and `germany`. But a page lies in one folder only, and then there is no place for the seasons. A new idea for sorting would also change the address of every page.

So all recipes stay in one folder, and **maps** do the sorting. A map is a page with a list of links. You can have as many as you like, and every recipe can stand in all of them.

# Recipes by origin

Create the folder `maps`. The type `OKF-Map` turns the page into a map. This example has four recipes, so that there is something to sort.

`my-cookbook/maps/recipes-by-origin.md`

```markdown
---
type: OKF-Map
title: "Recipes by origin"
description: "All recipes by the country they come from."
tags: [map, origin]
---

The country is the one a dish is usually traced to.

# Around the Mediterranean

## Italy

* [Asparagus risotto](../recipes/asparagus-risotto.md) - from the north
* [Spaghetti alla carbonara](../recipes/spaghetti-alla-carbonara.md) - from Rome

# Central and Western Europe

## Germany

* [Potato soup](../recipes/potato-soup.md) - in every family a different one

## United Kingdom

* [Apple crumble](../recipes/apple-crumble.md) - the cake without a base
```

The headings are the groups, and a heading below another one is a group within it. The text after a link is a short note.

# Recipes by season

`my-cookbook/maps/recipes-by-season.md`

```markdown
---
type: OKF-Map
title: "Recipes by season"
description: "What to cook in spring, summer, autumn and winter."
tags: [map, season]
---

A recipe that suits two seasons stands under both.

# Spring

* [Asparagus risotto](../recipes/asparagus-risotto.md) - with green asparagus

# Autumn

* [Apple crumble](../recipes/apple-crumble.md) - with sharp apples
* [Potato soup](../recipes/potato-soup.md) - with leek and nutmeg

# Winter

* [Potato soup](../recipes/potato-soup.md) - with leek and nutmeg
```

Potato soup stands here twice, in autumn and in winter. That is allowed. In the contents of the viewer you see it at both places, and for the order of reading its first place counts.

# List the maps

`my-cookbook/maps/index.md`

```markdown
# Maps

* [Recipes by origin](recipes-by-origin.md) - All recipes by the country they come from.
* [Recipes by season](recipes-by-season.md) - What to cook in spring, summer, autumn and winter.
```

Add the folder to the cover, `my-cookbook/index.md`, this time as the first line of the list, because most readers will begin with it.

```markdown
* [Maps](maps/index.md) - Ways through the recipes, by origin and by season.
```

# What the viewer does with a map

The start page of the bundle shows each map as a card. When you open one, the contents on the left follow the map, and **Previous** and **Next** lead from recipe to recipe in its order.

![Potato soup, read along the map by season, with the seasons in the contents on the left](images/step-4-map.png)

With **Read as one text** the viewer sets all recipes of a map one below the other, like a printed cookbook.

# Tags or maps

Both answer the question which recipes are Italian. They do it in different ways.

| | Tag | Map |
| --- | --- | --- |
| **Where it stands** | on each recipe | on a page of its own |
| **New recipe** | appears by itself | needs a line in the map |
| **Order and notes** | none | as you like |
| **Good for** | filtering and searching | reading and browsing |

Use tags for facts and maps for a view that somebody has thought about.

# More ideas

The finished cookbook has [eight maps](https://github.com/arpablo/HenniOKFExamples/tree/main/bundles/my-cookbook/maps). Among them are the recipes by time, for the evening after work, and all ingredients by the shelves of a shop. The map with [menus for guests](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/maps/menus-for-guests.md) does something no tag can do. It puts a starter, a main course and a dessert together and adds a plan for the day.

Now [step 5](step-5-equipment.md) adds the equipment.
