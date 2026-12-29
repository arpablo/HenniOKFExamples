---
type: Guide
title: How to add a term
description: The front matter of a definition and three questions to ask first.
tags: [okf, vocabulary]
generated: { by: claude-code/2.1.358, at: "2026-12-29T14:30:00Z" }
---

# The page of a type

```yaml
---
type: OKF-Typedef
title: Procedure
description: A sequence of steps that leads to a defined result.
x-okf-aliases: [Playbook, Runbook]
---
```

The title is the name, spelled as pages should write it. The description is one sentence. The text below the front matter may say when to use the type and when to use another one. The page belongs in the folder `types`.

A tag has the type `OKF-Tagdef` and belongs in the folder `tags`. Everything else is the same.

# Three questions first

* **Is there a name for it already?** Then add an alias to that page.
* **Does the word mean the same in every bundle?** An alias counts in the whole library. A bundle that uses the word for something else can be left out in the settings of the viewer.
* **Is one name wider than the other?** Then they are two terms. Espresso is a coffee, but not every page about coffee is about espresso.
