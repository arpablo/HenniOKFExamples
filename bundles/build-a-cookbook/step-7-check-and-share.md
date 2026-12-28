---
type: Tutorial
title: "Step 7, check it and share it"
description: "Look at the cookbook in the OKF Viewer, find broken links, and put the bundle into Git."
tags: [checking, publishing, tutorial]
generated: { by: claude-code/2.1.358, at: "2026-12-28T12:00:00Z" }
---

At the end of this step you have seen your cookbook as a website, you know that every link works, and others can read it.

# Look at it

You need Git and Node.js 22 or newer. Fetch the OKF Viewer into the folder in which `my-cookbook` lies, and install it.

```bash
git clone https://github.com/arpablo/HenniOKFMono.git
cd HenniOKFMono
npm ci
npm run viewer -- ../my-cookbook
```

Open `http://localhost:3382`. The viewer shows your cookbook at once. When you change a file, the page follows within a minute.

Take a walk through it as a guest would.

1. **The start page.** Do title and description say what the book is about? Is there a card for each map?
2. **A recipe.** Is the photo there, and does every ingredient lead somewhere?
3. **An ingredient.** Open **Page details** and **Connections**. Are the recipes there that use it?
4. **The path.** Open the map of the first carbonara and choose **Next** until the end.
5. **The search.** Type leek or a word of your own, and see whether the right pages come up.

# Give it the look of a cookbook

The OKF Viewer has a layout made for recipes, with photos on white linen. One more line in the front matter of the cover, `my-cookbook/index.md`, chooses it.

```yaml
x-okf-viewer-layout: cookbook
```

The pictures of the finished cookbook in this guide show it. The `x-` in front marks a key that OKF does not define. Other programs pass over it, so it does no harm. The layout recognises the parts of a recipe by their headings, which is one more reason to write Ingredients and Method the same way on every page.

# Check it

This command reads the bundle and names what is wrong, without starting the viewer.

```bash
npm run check-bundle -- ../my-cookbook --fail-on info
```

When all is well, the answer is one line. This is the one for the finished cookbook.

```text
my-cookbook: 138 pages, 0 errors, 0 warnings, 0 info, conformant with OKF 0.3
```

When something is wrong, the page and the place are named. Here somebody wrote `guancale` in the link.

```text
my-cookbook: 138 pages, 0 errors, 0 warnings, 1 info, conformant with OKF 0.3
  info    recipes/spaghetti-alla-carbonara.md:28  link-broken  The link ../ingredients/guancale.md leads to no page or file of the bundle.
```

| What it often finds | What to do |
| --- | --- |
| a link that leads to no page | write the page, or correct the path. The part `../` is easily forgotten |
| a page without a `type` | add it to the front matter |
| a map with an entry that leads nowhere | the recipe was renamed, so correct the link |

Some things only a person sees. Go through this list for each recipe.

* Does every ingredient of the list appear in the method, and the other way round?
* Are the amounts right for the number of servings?
* Does each step say how you can tell that it is done?
* Does the photo show this dish?
* Is there a warning where one is needed, such as for raw egg or hot fat?

# Share it

Put the folder into a Git repository.

```bash
cd ../my-cookbook
git init -b main
git add .
git commit -m "Add my cookbook"
git remote add origin https://<host>/<owner>/<repository>.git
git push -u origin main
```

An admin of an OKF Viewer adds the repository as a source of the kind Git. From then on every push reaches the readers. Others can also read the files at your Git host, because a bundle is plain Markdown.

Before you publish, think of the rights. A list of ingredients is usually free, but the text of a recipe from a book and its photo belong to somebody. Write the method in your own words and use your own pictures.

# Where to go from here

* **Add a new recipe.** Copy the form, link the ingredients, add it to the lists and to the maps.
* **Lay another path.** Think of one person who reads your book, and write the map for them.
* **Mark what you have cooked.** Add `verified` to the page, as [step 3](step-3-more-recipes.md#say-who-wrote-it) shows.
* **Keep a log.** A file `log.md` in the top folder tells what changed and when.
* **Add another type.** Techniques such as making a roux or sharpening a knife would be the next one. You know how it works by now.
