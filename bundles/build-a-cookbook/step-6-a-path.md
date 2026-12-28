---
type: Tutorial
title: "Step 6, a map as a path through the book"
description: "Use a map as a navigation path that leads a reader from page to page, across all folders."
tags: [maps, navigation, path, tutorial]
generated: { by: claude-code/2.1.358, at: "2026-12-28T12:00:00Z" }
---

At the end of this step a beginner can open your cookbook, click Next again and again, and arrive at a plate of carbonara.

# A web has no beginning

Your bundle is a web of pages by now. That is good for somebody who knows what to look for. A beginner stands in front of it and asks where to start.

A printed book answers with its page numbers. A bundle has none, and that is where a map comes in. **A map can be a navigation path.** It names pages in the order in which they should be read, and the viewer leads the reader along it.

![A bundle with three folders and two maps. One map leads from ingredients over tools to the recipe, the other passes only recipes](images/path-through-the-book.png)

Look at the red line. It does not care about folders. It starts with ingredients, goes on to the tools and ends at the recipe. The green line belongs to the map by season. It stays among the recipes and sorts them. Both maps exist at once, and no page had to move.

# Think of the reader first

A sorted list begins with the pages. A path begins with a person. Answer three questions before you write.

1. **Who walks it?** Somebody who has never made carbonara.
2. **Where do they want to arrive?** At the finished dish.
3. **What do they need to know, and when?** In the shop they need the ingredients. Before the stove is on they need the tools. Only then comes the recipe.

The answers to the third question are the groups of the map.

# Write the path

It is a page of the type `OKF-Map`, like those in [step 4](step-4-maps.md). New is only that it links pages from all folders.

`my-cookbook/maps/first-carbonara.md`

```markdown
---
type: OKF-Map
title: "Your first carbonara"
description: "A path from the shop to the table, through the ingredients and tools to the recipe."
tags: [map, path, beginners]
---

A path for somebody who has never made it. It begins in the shop and ends at the table. Read the first page and go on with Next.

# In the shop

* [Guanciale](../ingredients/guanciale.md) - the fat of the sauce, and what to take if you cannot get it
* [Pecorino](../ingredients/pecorino.md) - the salty one from Rome
* [Egg](../ingredients/egg.md) - very fresh, because the sauce is not cooked through
* [Spaghetti](../ingredients/spaghetti.md) - with a rough surface that holds the sauce
* [Black pepper](../ingredients/black-pepper.md) - whole peppercorns, not ground

# Before the stove is on

* [Grater](../equipment/grater.md) - its fine side for the cheese
* [Mortar and pestle](../equipment/mortar-and-pestle.md) - to crush the pepper coarsely
* [Whisk](../equipment/whisk.md) - to stir egg and cheese to a paste
* [Large pot](../equipment/large-pot.md) - big enough for 4 litres of water
* [Frying pan](../equipment/frying-pan.md) - cold this time, so that the fat melts slowly

# At the stove

* [Spaghetti alla carbonara](../recipes/spaghetti-alla-carbonara.md) - now you know everything it asks for

# When it has worked

* [Asparagus risotto](../recipes/asparagus-risotto.md) - creamy from starch and cheese as well, this time with rice
```

* **The headings are the stages of the way.** They say where the reader is, in the shop or at the stove.
* **The order is the message.** Guanciale comes first because it is the hardest to get.
* **The notes say why this page comes now.** The page of the frying pan tells you to heat the pan first. The note says that carbonara is an exception. Such a remark fits nowhere else, because it is true only on this path.
* **The last stage opens a door.** Who has made carbonara can go on with a risotto.

Add the line to the list of maps.

`my-cookbook/maps/index.md`

```markdown
* [Your first carbonara](first-carbonara.md) - A path from the shop to the table, through the ingredients and tools to the recipe.
```

# Walk along it

Open the start page of the cookbook and choose **Follow the map** on the card Your first carbonara. This is what a reader meets on the way.

![The page of pecorino on the path to the first carbonara, with the stages in the contents and the neighbours below](images/step-6-path.png)

* **The contents on the left are the path.** They show the stages and mark where you are. The folders are gone for the moment.
* **Next leads to the next page of the path.** From the last ingredient it goes to the first tool, although that lies in another folder.
* **The line above the title names the stage.** Here it is In the shop. Below the page stands how far you have come, such as page 2 of 12.
* **A link stays on the path when it can.** The recipe links guanciale. Click it, and you are back at its place in the map, with the same neighbours.
* **A link may also leave the path.** The recipe links the chef's knife, which is not part of the map. You read about it with the folders on the left. The Back button of the browser returns you to the path.

Nothing of this is written on the pages themselves. Guanciale has no line that says what comes next. If it had, it could belong to one path only.

# Read it in one go

A path is also a text. **Read as one text**, below the card of the map, puts all its pages on one page, with the stages as headings. **Open all** unfolds them. This is handy for reading in advance.

# One page, many paths

The same pages can serve readers who want very different things. You write another map for each of them and no new page.

| Reader | Path | Pages on the way |
| --- | --- | --- |
| A beginner | Your first carbonara | ingredients, tools, one recipe |
| Somebody who sets up a kitchen | The first five tools | five tools, then a recipe for each |
| A host | A menu for guests | starter, main course, dessert |
| A child who wants to help | Without knife and stove | recipes that need neither |

The first and the third are in the finished cookbook, as [Your first carbonara](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/maps/first-carbonara.md) and [Menus for guests](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/maps/menus-for-guests.md). The other two are ideas.

This works outside the kitchen as well. A manual can have one path for the first day and another for maintenance. A collection of company rules can have a path for new colleagues.

# What makes a good path

* **It has an aim.** The title says where it ends.
* **It is short.** Ten to fifteen pages are a good length. For more, write a second path.
* **It leaves things out.** Salt is an ingredient of carbonara and has a page, but nobody needs it on this path.
* **It names each page once.** A sorted map may repeat a page. On a path the second place would be skipped, because the first one counts for the order.
* **Somebody has walked it.** Click through it from the first page to the last before you show it to others.

# This guide is a path too

You may be walking on one right now. This guide has a map called [From one recipe to a cookbook](from-recipe-to-cookbook.md). It leads from the idea of OKF through all steps. Open it, and you see from the reader's side what you have just built.

The book is finished. [Step 7](step-7-check-and-share.md) checks it and brings it to other people.
