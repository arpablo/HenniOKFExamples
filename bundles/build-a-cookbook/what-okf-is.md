---
type: Guide
title: "OKF and what it gives you"
description: "The Open Knowledge Format in plain words, with a cookbook as the example, and what you gain from it as a reader and as a writer."
tags: [okf, concepts, benefits]
generated: { by: claude-code/2.1.358, at: "2026-12-28T12:00:00Z" }
---

# The trouble with recipes

Look at where your recipes are today. Some are on cards in a box, some are photos on your phone, some are bookmarks, and the best one is in an e-mail from your aunt. Each place has its own order, and none knows of the others.

Now try to answer a simple question. What can I cook tonight with the leek in the fridge? The knowledge is all there. It is only scattered, and nothing connects it.

The **Open Knowledge Format**, OKF for short, is a simple agreement on how to write knowledge down so that it stays together. It was made for knowledge of any kind, such as the tables of a company or the manual of a machine. A cookbook is a good way to learn it, because everyone knows what belongs into a recipe.

# The idea in four words

You need four words to understand OKF. Everything else follows from them.

## Bundle

A **bundle** is a folder with text files and pictures. The whole cookbook is one bundle. You can copy it, zip it, send it by e-mail or keep it in Git, and it stays the same cookbook.

## Concept

A **concept** is one page about one thing. Carbonara is a concept, and so are guanciale and the mortar. Each has a file of its own. This is the biggest difference from a document in a word processor, where all of it would stand in one long text.

## Front matter

The **front matter** is the label at the top of a page, between two lines of three dashes. It tells programs what a person sees at a glance.

```markdown
---
type: Recipe
title: "Spaghetti alla carbonara"
description: "Pasta from Rome with egg, pecorino and guanciale, creamy without any cream."
tags: [italy, all-year, main-course, pasta, egg, pork]
---
```

Only the `type` is required. You choose the word yourself, and `Recipe` is as good as any. The text below the label is for people. It is written in **Markdown**, plain text with a few marks, such as `#` for a heading and `*` for a list.

## Link

A **link** leads from one concept to another. The recipe says guanciale, and the word leads to the page about it. The links turn a pile of files into a web that you can walk through.

> [!NOTE]
> That is all you need to begin. The complete rules are at [okf.md](https://okf.md). They also cover things a cookbook seldom needs, such as proof that a number was computed in the approved way.

# What you gain when you read

* **You get an answer where the question comes up.** You read guanciale, wonder what it is, click, and know it. The page also says what you can take instead.
* **You find things from both sides.** The recipe leads to the leek, and the leek leads back to every recipe that uses it. That answers the question about your fridge.
* **You choose your own way in.** One evening you look for something Italian, the next for something that is ready in half an hour. Both are [maps](step-4-maps.md) over the same recipes.
* **You can be led.** A map can also be a [path](step-6-a-path.md) that takes you from page to page in a good order, so you do not have to know where to begin.
* **You see what you can rely on.** A page can say who wrote it and who has checked it. A dish somebody has cooked can be marked as such.

# What you gain when you write

* **You write everything once.** How to store pecorino stands on one page. When you learn something new, you change it there, and every recipe is up to date.
* **Your work belongs to you.** The files are plain text. Any editor on any computer opens them, today and in twenty years, also when the program you use now is gone.
* **You can begin small.** One recipe is already a complete bundle. You add pages when you need them and never have to plan everything first.
* **Nothing breaks.** A link to a page you have not written yet is allowed. It is simply a note of what is still missing.
* **You can work together.** In Git you see who changed what and when, and you can go back to an earlier version.
* **An AI assistant can help.** It reads the same files as you do, without a special connection. It can write new pages in the form of the old ones, and it can answer from your cookbook instead of from memory.

# One file, three readers

The same text file serves everyone, and nobody needs a copy in another format.

| Who reads | What they see |
| --- | --- |
| **You, in an editor** | plain text that you can read and change |
| **Your guests, in a viewer** | a page with photo, contents, search and maps |
| **An AI agent** | the type, the facts and the links, in the same place on every page |

# How it compares

| | Text document | Recipe app | OKF bundle |
| --- | --- | --- | --- |
| **Where the recipes are** | in one long file | often in the app's own database | in a folder of text files |
| **An ingredient** | is a word | is often a line in a list | can be a page with links |
| **Order** | one, from front to back | what the app offers | as many maps as you write |
| **Moving away** | copy and paste | if the app has an export | copy the folder |
| **Servings, timers, shopping list** | no | often | no |

The last line is meant seriously. OKF keeps knowledge. It does not convert four servings to six, and it does not ring when the pasta is done. If that is what you need most, a recipe app is the better choice.

# What OKF does not do for you

OKF says how the files look. It does not say what is in them. Which types you use, which headings a recipe has and how you spell your tags is up to you. This guide suggests the answers that the finished cookbook uses for its 20 recipes, and you can change every one of them.

OKF is also only the format. To see the files as a website you need a program that reads them. This guide uses the OKF Viewer. A few things here belong to the viewer and not to OKF, above all the maps. In any other program a map is still a page with a list of links that work.

Now that you know the idea, see [what you build](what-you-build.md).
