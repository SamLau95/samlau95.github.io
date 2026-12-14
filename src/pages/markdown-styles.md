---
layout: ../layouts/MarkdownLayout.astro
title: Markdown Styles
description: A reference page showing how each Markdown element is styled on this site.
---

<label class="rhythm-toggle not-prose fixed right-4 bottom-4 z-10 flex cursor-pointer items-center gap-2 border border-offblack/25 bg-offwhite px-3 py-2 text-sm font-semibold">
  <input type="checkbox" checked />
  Show rhythm grid
</label>

# Markdown Styles

This page shows every Markdown element styled by `MarkdownLayout`. Body text
is 18px with a 1.5 line height, with **bold text**, _italic text_, and
[a link to the homepage](/) inline.

## Headings

The `h1` above is large and tight. This `h2` has extra space above it to
separate sections.

### Third-level heading

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

#### Fourth-level heading

Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

## Links

Links are normal weight with an offset underline that fades on hover. Here's one
to [the Pathways 2027 page](/pathways-2027) and one to an
[external site](https://datascience.ucsd.edu/).

## Lists

An unordered list:

- First item with some text
- Second item with a [link](/)
- Third item with a nested list:
  - Nested item one
  - Nested item two

An ordered list:

1. Collect the data
2. Clean the data
3. Fit a model

## Blockquote

> Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor
> incididunt ut labore et dolore magna aliqua.

## Code

Inline code like `df.groupby("year").mean()` has no backticks around it.

A code block:

```python
import pandas as pd

df = pd.read_csv("data.csv")
df.groupby("year")["score"].mean()
```

## Table

| Model  | Parameters | Context |
| ------ | ---------- | ------- |
| Small  | 8B         | 32K     |
| Medium | 70B        | 128K    |
| Large  | 405B       | 128K    |

## Image

![The 2026 Pathways cohort](/pathways-2027/2026-cohort.jpg)

## Horizontal rule

Text above the rule.

---

Text below the rule.

## Escaping prose

<div class="not-prose mt-8 border border-offblack/25 px-4 py-3 text-sm font-semibold">
  This block uses <code>not-prose</code>, so only its own Tailwind classes apply.
</div>
