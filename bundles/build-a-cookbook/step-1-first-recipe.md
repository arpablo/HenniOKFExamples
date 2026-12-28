---
type: Tutorial
title: "Step 1, the first recipe"
description: "Create the bundle with one recipe, its photo, its list of ingredients and its method in numbered steps."
tags: [recipe, tutorial]
generated: { by: claude-code/2.1.358, at: "2026-12-28T10:43:00Z" }
---

# Create the folders

Make a folder `my-cookbook`, and in it the folders `recipes` and `images/recipes`. Use lowercase letters and hyphens in every name, because the names become part of the web address.

# Write the cover

The file `index.md` in the top folder is the cover. The lines between the dashes are its front matter, the label of the whole bundle.

`my-cookbook/index.md`

```markdown
---
okf_version: "0.3"
title: My Cookbook
description: The recipes we cook at home.
license: CC-BY-4.0
---

# My Cookbook

* [Recipes](recipes/index.md) - Everything we cook, from starters to desserts.
```

Each folder with pages has an `index.md` too. It has no front matter, only a title and the list of its pages.

`my-cookbook/recipes/index.md`

```markdown
# Recipes

* [Spaghetti alla carbonara](spaghetti-alla-carbonara.md) - Pasta from Rome with egg, pecorino and guanciale, creamy without any cream.
```

# Write the recipe

Put a photo of the dish into `images/recipes`. Then write the recipe.

`my-cookbook/recipes/spaghetti-alla-carbonara.md`

```markdown
---
type: Recipe
title: "Spaghetti alla carbonara"
description: "Pasta from Rome with egg, pecorino and guanciale, creamy without any cream."
tags: [italy, all-year, main-course, pasta, egg, pork]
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

* 400 g spaghetti
* 150 g guanciale
* 4 egg yolks and 1 whole egg
* 80 g pecorino, finely grated
* 1 tsp black peppercorns, coarsely crushed
* Salt for the pasta water

# Method

1. Bring 4 litres of water to the boil in the large pot and add 30 g of salt. That is a little less than usual, because guanciale and pecorino are salty.
2. Cut the guanciale into strips about 5 mm thick. Put them into the cold frying pan and let the fat melt over medium heat for 8 to 10 minutes, until the strips are crisp. Take the pan off the heat.
3. Crush the peppercorns in the mortar. Whisk the yolks, the whole egg, the pecorino and most of the pepper to a thick paste.
4. Cook the spaghetti until they are just firm to the bite. Scoop out a cup of the pasta water before you drain them.
5. Put the spaghetti into the pan with the guanciale and its fat and toss them for half a minute. The pan stays off the heat.
6. Stir 3 tbsp of the pasta water into the egg paste, pour it over the spaghetti and toss quickly until the sauce is glossy and clings to the pasta. Add a little more pasta water if it is too thick.
7. Serve at once with the rest of the pepper.

# Good to know

* **No guanciale?** Pancetta comes close. Smoked bacon works too, but gives the dish a smoky taste it does not have in Rome.
* **If the sauce stays thin,** hold the pan over low heat for a few seconds and keep tossing.
* The egg in the sauce is only warmed, not cooked through. Use very fresh eggs, and choose another dish for small children, pregnant women and people with a weak immune system.
```

![The recipe as a page in the OKF Viewer, with its photo and the facts](images/step-1-recipe.png)

# Why it is built like this

* **The front matter** has a `type`, a `title`, a `description` and `tags`. OKF requires only the `type`. The description appears in lists and search results, so it should make sense without the page.
* **The tags** hold the words you may want to filter by, such as the country and the course. Take them from a small set of words and write each one the same way everywhere.
* **At a glance** is a table, because everyone looks for the time and the number of servings first.
* **The ingredients** are a list with the amount in front, in the order in which they are used.
* **The method** is a numbered list. A step says what to do, for how long, and how you can tell that it is done. A minute means something else on every stove, crisp does not.
* **Good to know** takes everything that would interrupt the cooking, such as what to do when an ingredient is missing.

The headings are the same in every recipe. Readers find their place at once, and so does a program or an AI agent that reads the bundle.

Next comes [step 2](step-2-ingredients.md), which turns the ingredients into pages.
