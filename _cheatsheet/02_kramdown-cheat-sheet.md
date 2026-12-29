---
title: kramdown cheatsheet
subtitle: What kramdown adds to Markdown
excerpt: Attributes, tables of contents, definition lists, abbreviations and other kramdown syntax, each with its result.
categories: [tutorial]
tags: [starter, syntax, kramdown]
series:
  - id: cheatsheets
    order: 2
---

{% include snippets/series-chapters.html %}

kramdown is the Markdown processor that Jekyll uses. It reads the syntax in the
[Markdown cheatsheet](./01-markdown-cheat-sheet) and adds more, such as classes
and tables of contents. Its [quick reference](https://kramdown.gettalong.org/quickref.html)
has more examples.

## Attributes

Braces with a colon add a class, an ID or any other attribute. After a
paragraph, they apply to all of it. Right after formatted text, only to that text:

```markdown
Check the opening hours before you go.
{: #hours .callout-note}

This word is *red*{: .fg-danger}.

This is <span class="chulapa">chulapa2</span> in its typeface.

A [link](https://kramdown.gettalong.org "The kramdown website") can have a title.
```

Check the opening hours before you go.
{: #hours .callout-note}

This word is *red*{: .fg-danger}.

This is <span class="chulapa">chulapa2</span> in its typeface.

A [link](https://kramdown.gettalong.org "The kramdown website") can have a title.

## Line breaks

Two spaces at the end of a line start a new one in the same paragraph:

```markdown
This is a paragraph  
with a line break.
```

This is a paragraph  
with a line break.

## Table of contents

This list links to the sections of the page. kramdown replaces its only item:

```markdown
* This text does not appear. Use 1. instead of * for a numbered list.
{:toc}
```

* This text does not appear. Use 1. instead of * for a numbered list.
{:toc}

Set the heading levels it lists in `_config.yml`:

```yaml
kramdown:
  toc_levels: 2..6
```

To leave a heading out of every table of contents, add `no_toc` below it:

```markdown
### This heading is not in the table of contents
{: .no_toc}
```

### This heading is not in the table of contents
{: .no_toc}

The "On this page" index comes from <span class="chulapa">chulapa2</span>, with
`show_sidetoc: true`. See
[Tables of contents](https://dieghernan.github.io/chulapa2/docs/front-matter#tables-of-contents).

## Definition lists

```markdown
Stall
: A table where a vendor sells.
: Also, a small shop in a market.

Vendor
: The person who sells.
```

Stall
: A table where a vendor sells.
: Also, a small shop in a market.

Vendor
: The person who sells.

## Tables with sections

A line of hyphens starts a new table body, and a line of equals signs starts
the footer:

```markdown
| Stall | Item | Price |
|:------|:----:|------:|
| Fruit | Apples | 2.50 |
| Fruit | Pears | 2.80 |
|----
| Bakery | Bread | 1.20 |
|=====
| Total | | 6.50 |
{: .table .table-sm}
```

| Stall | Item | Price |
|:------|:----:|------:|
| Fruit | Apples | 2.50 |
| Fruit | Pears | 2.80 |
|----
| Bakery | Bread | 1.20 |
|=====
| Total | | 6.50 |
{: .table .table-sm}

A table without attributes takes the theme's style. One with its own
attributes keeps only the classes you write, so include `.table`.

## Nested quotes

```markdown
> A quote.
>
> > Another quote inside it.
>
> The first quote continues.
```

> A quote.
>
> > Another quote inside it.
>
> The first quote continues.

## Abbreviations

Define an abbreviation once, and every use of it on the page shows its
meaning on hover:

```markdown
Jekyll writes HTML pages.

*[HTML]: HyperText Markup Language
```

Jekyll writes HTML pages.

*[HTML]: HyperText Markup Language

## Comments and raw text

```markdown
This sentence is visible.
{::comment}
This one stays in the source file.
{:/comment}

Here, {::nomarkdown}**the asterisks**{:/} are not formatting.
```

This sentence is visible.
{::comment}
This one stays in the source file.
{:/comment}

Here, {::nomarkdown}**the asterisks**{:/} are not formatting.

## Markdown inside HTML

kramdown does not read Markdown inside an HTML block unless it has
`markdown="1"`:

```html
<div markdown="1">
- A list
- with **bold** text
</div>
```

<div markdown="1">
- A list
- with **bold** text
</div>
