---
type: Tutorial
title: "Step 2, a page for every ingredient"
description: "Turn the ingredients into concepts of their own and link them from the recipe."
tags: [ingredients, links, tutorial]
generated: { by: claude-code/2.1.358, at: "2026-12-28T10:43:00Z" }
---

# When something deserves its own page

In step 1 guanciale was a word in a list. Now it becomes a concept. A thing deserves a page when at least one of these is true.

* You would look it up by itself, such as how long an ingredient keeps.
* Several pages need the same information. Written once and linked, it never contradicts itself.
* You want to know where it is used.

All three hold for ingredients. Water has no page in the cookbook, because there is nothing to say about it.

# Write the page of an ingredient

Create the folders `ingredients` and `images/ingredients`, put the photo there and write the page.

`my-cookbook/ingredients/guanciale.md`

```markdown
---
type: Ingredient
title: "Guanciale"
description: "Cured pork cheek from central Italy, the fat for carbonara."
tags: [meat]
---

![A cured pork cheek with a peppered rind and cut slices](../images/ingredients/guanciale.jpg)

# At a glance

| | |
| --- | --- |
| **Kind** | Meat |
| **Season** | All year |
| **Storing** | Wrapped in the fridge for several weeks |
| **Instead** | Pancetta, or bacon, which adds smoke |

# Choosing

It is cured with salt and pepper, dried for some weeks and not smoked. It is fattier than pancetta and tastes stronger. The name comes from guancia, the Italian word for cheek.

# In the kitchen

Cut off the rind and start it in a cold pan, so that the fat melts slowly. This fat is part of the sauce.
```

The page holds only what is true in every recipe. How much of it goes into the pan is a matter of the recipe and stays there.

Write the pages of the other ingredients the same way, here spaghetti, egg, pecorino, black pepper, salt. Give the folder its list.

`my-cookbook/ingredients/index.md`

```markdown
# Ingredients

* [Black pepper](black-pepper.md) - Dried berries that give heat and scent when they are freshly ground.
* [Egg](egg.md) - It binds, thickens, loosens and is a meal of its own.
* [Guanciale](guanciale.md) - Cured pork cheek from central Italy, the fat for carbonara.
* [Pecorino](pecorino.md) - A salty hard cheese of sheep's milk, at home in Rome and Sardinia.
* [Salt](salt.md) - The most important seasoning, coarse for the mortar and fine for the pan.
* [Spaghetti](spaghetti.md) - Long pasta of durum wheat for smooth sauces.
```

And add the folder to the cover, `my-cookbook/index.md`, below the line of the recipes.

```markdown
* [Ingredients](ingredients/index.md) - How to choose, store and replace them.
```

# Link them from the recipe

Only the list of ingredients changes. Each name becomes a link, and the amount stays outside it.

`my-cookbook/recipes/spaghetti-alla-carbonara.md`

```markdown
# Ingredients

* 400 g [spaghetti](../ingredients/spaghetti.md)
* 150 g [guanciale](../ingredients/guanciale.md)
* 4 [egg](../ingredients/egg.md) yolks and 1 whole egg
* 80 g [pecorino](../ingredients/pecorino.md), finely grated
* 1 tsp [black peppercorns](../ingredients/black-pepper.md), coarsely crushed
* [Salt](../ingredients/salt.md) for the pasta water
```

* A link has the text in square brackets and the path in round ones. `../` goes up one folder.
* The text of the link may bend to the sentence. The list says black peppercorns, and the page is called Black pepper.
* Link each ingredient once, in the list. Links in every step of the method would only distract while you cook.
* In the section Good to know, a replacement is worth a link as well, such as bacon in place of guanciale. A link to a page that does not exist yet is allowed. The viewer notes it as open.

# Find every recipe with an ingredient

You may want to write a list of recipes on the page of guanciale. Do not. You would have to change it with every new recipe, and one day you would forget it.

The link from the recipe is enough. The viewer turns it around. Open an ingredient, then **Page details** and **Connections**, and you see every page that links to it.

![The page of guanciale with its page details, where the recipe that uses it is named](images/step-2-connections.png)

Next comes [step 3](step-3-more-recipes.md), more recipes.
