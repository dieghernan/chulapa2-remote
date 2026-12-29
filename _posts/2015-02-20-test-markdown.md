---
title: Test markdown
subtitle: Each post also has a subtitle
excerpt: Bold text, headings, tables, images and other regular Markdown in a post.
tags: [markdown, exciting-stuff]
---

You can write regular [Markdown](https://www.markdowntutorial.com/) here and Jekyll will automatically convert it to a nice webpage.  I strongly encourage you to [take 5 minutes to learn how to write in Markdown](https://www.markdowntutorial.com/) — it'll teach you how to transform regular text into bold/italics/headings/tables/etc.

**Here is some bold text**

## Here is a secondary heading

Here's a useless table:
 
| Number | Next number | Previous number |
| :------ |:--- | :--- |
| Five | Six | Four |
| Ten | Eleven | Nine |
| Seven | Eight | Six |
| Two | Three | One |
 

How about a yummy crepe?

![Crepes with strawberries, blueberries and cream on a white plate](https://images.unsplash.com/photo-1625624548901-1da0c5223322?auto=compress&fm=webp&fit=crop&w=800&q=80){: loading="lazy" width="800" height="533"}

Here's a code chunk:

~~~
var foo = function(x) {
  return(x + 5);
}
foo(3)
~~~

And here is the same code with syntax highlighting:

```javascript
var foo = function(x) {
  return(x + 5);
}
foo(3)
```

{% include photo-credit.html id="crepes" %}
