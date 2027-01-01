---
title: Markdown cheatsheet
subtitle: The basic syntax of your pages
excerpt: Text, links, lists, code, tables, images and formulas in Markdown, each with its result.
categories: [tutorial]
tags: [starter, syntax, markdown]
series:
  - id: cheatsheets
    order: 1
---

{% include snippets/series-chapters.html %}

Markdown formats plain text with a few symbols. [John Gruber](https://daringfireball.net/projects/markdown/)
published it in 2004, and Jekyll turns it into the HTML of your pages. Each
example shows what you write, and then the result. The
[Markdown Guide](https://www.markdownguide.org/basic-syntax/) explains the
syntax in more depth.

## Text

```markdown
Text can be **bold**, _italic_ or ~~strikethrough~~, and `code` keeps its symbols.

A blank line starts a new paragraph.
```

Text can be **bold**, _italic_ or ~~strikethrough~~, and `code` keeps its symbols.

A blank line starts a new paragraph.

You can also type emoji: 👍🏻⭐️🏆

## Links

```markdown
[Open the kramdown cheatsheet](./02-kramdown-cheat-sheet)

Angle brackets turn an address into a link: <https://www.markdownguide.org>, <hello@example.com>
```

[Open the kramdown cheatsheet](./02-kramdown-cheat-sheet)

Angle brackets turn an address into a link: <https://www.markdownguide.org>, <hello@example.com>

## Headings

The page title is the level 1 heading, so start your sections at level 2 and
do not skip levels.

```markdown
## Heading 2

### Heading 3

#### Heading 4

##### Heading 5

###### Heading 6
```

## Heading 2
{: .no_toc}

### Heading 3
{: .no_toc}

#### Heading 4
{: .no_toc}

##### Heading 5
{: .no_toc}

###### Heading 6
{: .no_toc}

## Quotes

```markdown
> This is a quote.
>
> It can have several paragraphs.
```

> This is a quote.
>
> It can have several paragraphs.

## Code

Write the language after the opening backticks to color the code:

````markdown
```js
// JavaScript
const greet = (name) => `Hello, ${name}`;
```

```ruby
# Ruby
puts "Hello, Madrid"
```

```html
<!-- HTML -->
<p>This is a paragraph.</p>
```
````

```js
// JavaScript
const greet = (name) => `Hello, ${name}`;
```

```ruby
# Ruby
puts "Hello, Madrid"
```

```html
<!-- HTML -->
<p>This is a paragraph.</p>
```

A long line scrolls instead of wrapping:

```
This line is long enough to show that code blocks do not wrap: they scroll horizontally when a line does not fit in the column, on phones and on wide screens alike.
```

## Lists

```markdown
* Unordered lists use asterisks,
* minus or plus signs.

1. Ordered lists use numbers.
2. Indent a list to nest it.
    * Like this one.
    * Or this one.
7. The numbers you write do not matter, only that they are numbers.

    Indent a paragraph to keep it in its item.

A task list:

- [x] This task is complete
- [ ] This task is pending
```

* Unordered lists use asterisks,
* minus or plus signs.

1. Ordered lists use numbers.
2. Indent a list to nest it.
    * Like this one.
    * Or this one.
7. The numbers you write do not matter, only that they are numbers.

    Indent a paragraph to keep it in its item.

A task list:

- [x] This task is complete
- [ ] This task is pending

## Tables

Colons in the second row align each column:

```markdown
| Left | Center | Right |
|:-----|:------:|------:|
| Bread | Bakery | 1.20 |
| Apples | Fruit stall | 2.50 |
```

| Left | Center | Right |
|:-----|:------:|------:|
| Bread | Bakery | 1.20 |
| Apples | Fruit stall | 2.50 |

## Footnotes

```markdown
Here is a short footnote,[^1] and here is a longer one.[^bignote]

[^1]: This is the first footnote.

[^bignote]: This one has several paragraphs and code.

    Indent paragraphs to keep them in the footnote.

    `{ my code }`
```

Here is a short footnote,[^1] and here is a longer one.[^bignote]

[^1]: This is the first footnote.

[^bignote]: This one has several paragraphs and code.

    Indent paragraphs to keep them in the footnote.

    `{ my code }`

The notes collect at the end of the page.

## Horizontal rules

```markdown
Three hyphens or asterisks, with blank lines around them, draw a rule.

---
```

Three hyphens or asterisks, with blank lines around them, draw a rule.

---

## Images

The text in brackets describes the image to people who cannot see it.
Use kramdown attributes to give the browser the image's width and height
in pixels so it can reserve space before the image loads. Use `loading="lazy"`
for images well below the first screen.

```markdown
![A black puppy looking up](https://picsum.photos/id/237/120/120.webp){: loading="lazy" width="120" height="120"}

![A laptop on a desk](https://picsum.photos/id/180/800/400.webp){: loading="lazy" width="800" height="400"}
```

![A black puppy looking up](https://picsum.photos/id/237/120/120.webp){: loading="lazy" width="120" height="120"}

![A laptop on a desk](https://picsum.photos/id/180/800/400.webp){: loading="lazy" width="800" height="400"}

To keep pages fast, see
[Optimize your images](https://dieghernan.github.io/chulapa2/docs/optimize-images).

## HTML

Markdown accepts HTML for what it has no symbols for, such as keys:

```html
Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to search.
```

Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to search.

## Formulas

MathML writes formulas in HTML, without a script:

```html
<math display="block">
  <mi>A</mi><mo>=</mo><mi>π</mi><msup><mi>r</mi><mn>2</mn></msup>
</math>
```

<math display="block">
  <mi>A</mi><mo>=</mo><mi>π</mi><msup><mi>r</mi><mn>2</mn></msup>
</math>
