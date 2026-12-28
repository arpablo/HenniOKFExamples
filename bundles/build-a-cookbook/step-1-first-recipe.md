---
type: Tutorial
title: "Step 1, the first recipe"
description: "Create the bundle with one recipe, its photo, its list of ingredients and its method in numbered steps."
tags: [recipe, tutorial]
generated: { by: claude-code/2.1.358, at: "2026-12-28T12:00:00Z" }
---

At the end of this step you have a complete bundle with a single recipe. It has a cover, a list and one page.

# Create the folders

Make a folder `my-cookbook`, and in it the folders `recipes` and `images/recipes`. Use lowercase letters and hyphens in every name, because the names become part of the web address.

```text
my-cookbook/
  recipes/
  images/
    recipes/
```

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

| Line | What it says |
| --- | --- |
| `okf_version` | the version of OKF you follow. The quotes keep it a text and not a number |
| `title` | the name of the cookbook |
| `description` | one sentence for the list of all bundles |
| `license` | what others may do with it. CC-BY-4.0 lets them use it when they name you |

Below stands what a reader sees first. Each line of the list has a link and, after the hyphen, a few words about what waits there.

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

# The marks in the text

These few marks are all the Markdown a recipe needs.

| You write | You get |
| --- | --- |
| `# Method` | a heading. Two of the signs make a smaller one |
| `* 400 g spaghetti` | a point in a list |
| `1. Bring the water to the boil.` | a numbered step |
| `**No guanciale?**` | bold text |
| `![Text](path.jpg)` | a picture. The text is for people who cannot see it |
| `[Text](path.md)` | a link to another page |
| `\| Serves \| 4 \|` | a row of a table |

Leave an empty line between a heading, a paragraph and a list. Without it some programs run them together.

# Why it is built like this

* **The front matter** has a `type`, a `title`, a `description` and `tags`. OKF requires only the `type`. The description appears in lists and search results, so it should make sense without the page.
* **The tags** hold the words you may want to filter by, such as the country and the course. Take them from a small set of words and write each one the same way everywhere.
* **At a glance** is a table, because everyone looks for the time and the number of servings first.
* **The ingredients** are a list with the amount in front, in the order in which they are used.
* **The method** is a numbered list. A step says what to do, for how long, and how you can tell that it is done. A minute means something else on every stove, crisp does not.
* **Good to know** takes everything that would interrupt the cooking, such as what to do when an ingredient is missing.

The headings are the same in every recipe. Readers find their place at once, and so does a program or an AI agent that reads the bundle.

# A good step and a weak one

The method is the part that is worth the most care. Compare these two.

| Weak | Good |
| --- | --- |
| Fry the guanciale. | Put the strips into the cold frying pan and let the fat melt over medium heat for 8 to 10 minutes, until they are crisp. |
| Add the egg. | Take the pan off the heat first, or the egg turns into scrambled egg. |

The good one names the vessel, the heat, the time and the sign. If a step can go wrong, it also says why.

# What you have now

```text
my-cookbook/
  index.md
  recipes/
    index.md
    spaghetti-alla-carbonara.md
  images/
    recipes/
      spaghetti-alla-carbonara.jpg
```

This is a valid bundle. If you want to see it as a website right away, jump to [step 7](step-7-check-and-share.md#look-at-it) and come back.

# What easily goes wrong

* **The front matter shows up as text.** The three dashes must be the very first line of the file, with nothing above them.
* **The title breaks the page.** Put a title or a description in quotes when it contains a colon.
* **The photo is missing.** The path starts at the file of the recipe. `../` leaves the folder `recipes`, and `images/recipes/` leads on from there.

Next comes [step 2](step-2-ingredients.md), which turns the ingredients into pages.
