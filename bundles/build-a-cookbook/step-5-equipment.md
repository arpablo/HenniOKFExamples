---
type: Tutorial
title: "Step 5, pages for the equipment"
description: "Add knives, the mortar and machines as concepts, and link them from the recipe."
tags: [equipment, links, tutorial]
generated: { by: claude-code/2.1.358, at: "2026-12-29T10:45:00Z" }
---

At the end of this step the recipe also links its tools, and the cookbook has all its kinds of pages.

# The same idea again

A recipe asks for a mortar. Which one, how do you use it, and what if you have none? The answer is the same in every recipe, so it gets a page. You know the way from [step 2](step-2-ingredients.md).

Create the folders `equipment` and `images/equipment` and write the page.

`my-cookbook/equipment/mortar-and-pestle.md`

```markdown
---
type: Equipment
title: "Mortar and pestle"
description: "A heavy bowl with a club for grinding spices, pastes and pesto."
tags: [hand-tools]
---

![A granite mortar with a pestle and peppercorns](../images/equipment/mortar-and-pestle.jpg)

# At a glance

| | |
| --- | --- |
| **Kind** | Hand tools |
| **Size** | Granite, inner width 12 cm or more |
| **Instead** | A spice mill for dry spices, a food processor for pastes |
| **Cleaning** | With hot water and a brush, without soap if the stone is porous |

# What it is good for

A mortar crushes and does not cut. That sets free the oils of herbs and spices and gives a softer taste. It should be heavy, so that it stays in its place, and rough inside.

# How to use it

Strike hard seeds with short blows and rub them fine in circles. Coarse salt helps with garlic and herbs. Grind a handful of raw rice in a new granite mortar and throw it away, until the powder stays white.
```

The table differs from that of an ingredient. A tool has a size and has to be cleaned, but it has no season. Each type has its own form, and all pages of a type share it.

# How fine should it be

Knives are a good example. One page called Knives would be too coarse, because a recipe wants to say which one. A page for each brand would be too fine. The finished cookbook has one page for each kind of knife that is used differently.

| Knife | What it does |
| --- | --- |
| [Chef's knife](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/equipment/chefs-knife.md) | chops vegetables, herbs and meat |
| [Paring knife](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/equipment/paring-knife.md) | peels and trims in the hand |
| [Bread knife](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/equipment/bread-knife.md) | saws through a crust |
| [Boning knife](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/equipment/boning-knife.md) | takes meat off the bone |
| [Tomato knife](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/equipment/tomato-knife.md) | cuts a tight skin without squeezing |

# Link it from the recipe

The recipe gets a new section between the ingredients and the method.

`my-cookbook/recipes/spaghetti-alla-carbonara.md`

```markdown
# Equipment

* [Large pot](../equipment/large-pot.md)
* [Frying pan](../equipment/frying-pan.md)
* [Grater](../equipment/grater.md)
* [Whisk](../equipment/whisk.md)
* [Mortar and pestle](../equipment/mortar-and-pestle.md)
* [Chef's knife](../equipment/chefs-knife.md)
* [Cutting board](../equipment/cutting-board.md)
```

Write the pages of the other tools too, and give the folder its list.

`my-cookbook/equipment/index.md`

```markdown
# Equipment

* [Chef's knife](chefs-knife.md) - The large all-round knife for chopping vegetables, herbs and meat.
* [Cutting board](cutting-board.md) - The base for every knife, large and steady.
* [Frying pan](frying-pan.md) - A wide, flat pan for browning meat, vegetables and pancakes.
* [Grater](grater.md) - It turns cheese, vegetables, zest and nutmeg into shreds or powder.
* [Large pot](large-pot.md) - A tall pot for pasta, soup and everything that needs a lot of water.
* [Mortar and pestle](mortar-and-pestle.md) - A heavy bowl with a club for grinding spices, pastes and pesto.
* [Whisk](whisk.md) - A balloon of wire that brings air and smoothness into liquids.
```

The last line of the cover, `my-cookbook/index.md`, leads there.

```markdown
* [Equipment](equipment/index.md) - What each tool is good for.
```

Add the section Equipment to your form from [step 3](step-3-more-recipes.md), so that the next recipe has it from the start.

# How it looks from above

Open the recipe, then **Page details** and **Connections**, and choose **Graph of this page**. The graph takes the place of the text, and **Back to the page** leads back.

![The graph of the recipe, with its ingredients, its equipment and the maps around it](images/step-5-graph.png)

The recipe stands in the middle, and everything it needs stands around it. With every new recipe the pages come closer together, because they share onions, pans and knives.

The page is finished. This is how the [recipe](https://github.com/arpablo/HenniOKFExamples/blob/main/bundles/my-cookbook/recipes/spaghetti-alla-carbonara.md) stands in My Cookbook, with the line that says who wrote it.

```markdown
---
type: Recipe
title: "Spaghetti alla carbonara"
description: "Pasta from Rome with egg, pecorino and guanciale, creamy without any cream."
tags: [italy, all-year, main-course, pasta, egg, pork]
generated: { by: claude-code/2.1.358, at: "2026-12-28T10:43:00Z" }
---

![Spaghetti alla carbonara](../images/recipes/spaghetti-alla-carbonara.jpg)

Five ingredients and salt make this dish. The sauce comes from egg yolk, cheese and a little of the pasta water, which thicken in the heat of the spaghetti. The pan must be off the heat when the egg goes in, or it turns into scrambled egg.

# At a glance

| | |
| --- | --- |
| **Origin** | Italy, Rome |
| **Season** | All year |
| **Course** | Main course |
| **Serves** | 4 |
| **Preparation** | 10 minutes |
| **Cooking** | 15 minutes |
| **Ready in** | 25 minutes |

# Ingredients

* 400 g [spaghetti](../ingredients/spaghetti.md)
* 150 g [guanciale](../ingredients/guanciale.md)
* 4 [egg](../ingredients/egg.md) yolks and 1 whole egg
* 80 g [pecorino](../ingredients/pecorino.md), finely grated
* 1 tsp [black peppercorns](../ingredients/black-pepper.md), coarsely crushed
* [Salt](../ingredients/salt.md) for the pasta water

# Equipment

* [Large pot](../equipment/large-pot.md)
* [Frying pan](../equipment/frying-pan.md)
* [Grater](../equipment/grater.md)
* [Whisk](../equipment/whisk.md)
* [Mortar and pestle](../equipment/mortar-and-pestle.md)
* [Chef's knife](../equipment/chefs-knife.md)
* [Cutting board](../equipment/cutting-board.md)

# Method

1. Bring 4 litres of water to the boil in the large pot and add 30 g of salt. That is a little less than usual, because guanciale and pecorino are salty.
2. Cut the guanciale into strips about 5 mm thick. Put them into the cold frying pan and let the fat melt over medium heat for 8 to 10 minutes, until the strips are crisp. Take the pan off the heat.
3. Crush the peppercorns in the mortar. Whisk the yolks, the whole egg, the pecorino and most of the pepper to a thick paste.
4. Cook the spaghetti until they are just firm to the bite. Scoop out a cup of the pasta water before you drain them.
5. Put the spaghetti into the pan with the guanciale and its fat and toss them for half a minute. The pan stays off the heat.
6. Stir 3 tbsp of the pasta water into the egg paste, pour it over the spaghetti and toss quickly until the sauce is glossy and clings to the pasta. Add a little more pasta water if it is too thick.
7. Serve at once with the rest of the pepper.

# Good to know

* **No guanciale?** Pancetta comes close. [Smoked bacon](../ingredients/bacon.md) works too, but gives the dish a smoky taste it does not have in Rome.
* **If the sauce stays thin,** hold the pan over low heat for a few seconds and keep tossing.
* The egg in the sauce is only warmed, not cooked through. Use very fresh eggs, and choose another dish for small children, pregnant women and people with a weak immune system.
```

# What easily goes wrong

* **Every spoon gets a page.** Ask whether there is something to say about it. If not, leave it a word.
* **The recipe explains the tool.** How to clean a mortar belongs on its page, and only once.

You now have many pages that hang together. [Step 6](step-6-a-path.md) lays a path through them.
