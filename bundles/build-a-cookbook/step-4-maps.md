---
type: Tutorial
title: "Step 4, maps by origin and season"
description: "Sort the same recipes in several ways with pages of the type OKF-Map."
tags: [maps, tutorial]
generated: { by: claude-code/2.1.358, at: "2026-12-28T12:00:00Z" }
---

At the end of this step the same recipes can be read by country and by season, without moving or copying a single page.

# What a map is

So far your pages have one order, that of the folders. It is the order of a cupboard. It tells you where a page lies, not in which order you should read.

A **map** adds an order. It is a page of its own with a list of links, and it can do two jobs.

* **It sorts.** Recipes by origin, by season, by time. The reader looks around and picks something. You build two such maps in this step.
* **It leads.** The links form a path, and the reader follows it from page to page. You build one in [step 6](step-6-a-path.md), when there are ingredients and tools to pass on the way.

Both are written in the same way. The difference is only what you have in mind when you choose the order.

# Why not folders

You could put the recipes into folders such as `italy` and `germany`. But a page lies in one folder only, and then there is no place for the seasons. A new idea for sorting would also change the address of every page.

So all recipes stay in one folder, and maps do the sorting. You can have as many as you like, and every recipe can stand in all of them.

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

The headings are the groups, and a heading below another one is a group within it. The text after a link is a short note. The page of each recipe stays as it is. It does not know that it stands in a map.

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

The start page of the bundle shows each map as a card. When you open one, it takes the place of the folders. The contents on the left show its groups, and **Previous** and **Next** lead to the neighbours in the map.

![Potato soup, read along the map by season, with the seasons in the contents on the left](images/step-4-map.png)

Try it with potato soup. Coming from the map by season, the next page in the finished cookbook is a dish for winter. Coming from the map by origin, it is a dish from Austria. The page is the same, only the way through is different.

# Folder, tag or map

All three put pages into an order. They do it in different ways.

| | Folder | Tag | Map |
| --- | --- | --- | --- |
| **Where it stands** | in the place of the file | on each recipe | on a page of its own |
| **A recipe can be in** | one | several | several |
| **A new recipe** | is put there | appears by itself | needs a line in the map |
| **Order and notes** | those of the `index.md` | none | as you like |
| **Good for** | storing | filtering and searching | browsing and being led |

Use folders for the kinds of pages, tags for facts, and maps for a view that somebody has thought about.

# More ideas

The finished cookbook has [nine maps](https://github.com/arpablo/HenniOKFExamples/tree/main/bundles/my-cookbook/maps). Among them are the recipes by time, for the evening after work, and all ingredients by the shelves of a shop. The map with [menus for guests](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/maps/menus-for-guests.md) does something no tag can do. It puts a starter, a main course and a dessert together and adds a plan for the day.

# What easily goes wrong

* **The map stays empty.** The links must stand in a list, each line with a star in front.
* **A new recipe is missing in the map.** A map does not fill itself. After each new recipe, go through your maps.
* **The map is an ordinary page.** Check the type. It is `OKF-Map`, with capital letters and a hyphen.

Now [step 5](step-5-equipment.md) adds the equipment.
