---
layout: page
title: Style guide
noindex: true
---

## Markdown

Use Markdown syntax by default before using inline HTML elements.

Create HTML `<div>` elements by inserting `{:}` above the text block. CSS classes can be applied to the syntax: `{:.class-name}`, `{:.class-one .class-two}`

[Images](#images) can also be inserted without markdown.

[Links to **internal pages**]({% post_url 2025-06-02-write-more-reliable-javascript-with-optional-chaining %}) will used the `post_url` tag. **External links** should use the `{:target="_blank"}{:rel="noopener noreferrer"}` standard.

###  Syntax tips 

Kramdown lets you avoid paragraph tags for images. Using Markdown like this...

```html
this is
{::nomarkdown}
<img class="test" />
{:/}
this
```

...results in this output:

```html
<p>this is</p>
<img class="test" />
<p>this</p>
```

<hr class="border-rule" />

## Headings

There are three primary heading styles used:

# Heading 1 (h1)
## Heading 2 (h2)
### Heading 3 (h3)

<hr class="border-rule" />

## Code

Inline code is available with the `<code>` element. Snippets of multiple lines of code are supported through Prism.js. Longer lines will automatically scroll horizontally when needed.

```javascript
// Example can be run directly in your JavaScript console

// Create a function that takes two arguments and returns the sum of those arguments
let adder = new Function('a', 'b', 'return a + b');

// Call the function
adder(2, 6);
// > 8
```

<!--
You may also optionally show code snippets with line numbers. Add `linenos` to the Prism tags.

```javascript
{% highlight javascript linenos %}
// Example can be run directly in your JavaScript console

// Create a function that takes two arguments and returns the sum of those arguments
let adder = new Function("a", "b", "return a + b");

// Call the function
adder(2, 6);
// > 8
<!--{% endhighlight %}
```
-->

<hr class="border-rule" />

## Media

### Images

There are two main image sizes, medium and large.

#### Medium

{::nomarkdown}
<div class="page__image--center page__image--md">
  <img src="https://placehold.co/600x400" alt="Large example image">
</div>
{:/}

#### Large

{::nomarkdown}
<div class="page__image--center page__image--lg">
  <img src="https://placehold.co/600x400" alt="Large example image">
</div>
{:/}

<hr class="border-rule" />

## Callouts

#### Notification

{::nomarkdown}
<aside class="message notification" role="note">
{:/}

<div class="note-heading pin">Good to know</div>

Use `markdown="span"` on the `note-heading` element if smart quotes need to be rendered.

{::nomarkdown}
</aside>
{:/}

#### Highlight

{::nomarkdown}
<aside class="message highlight" role="note">
{:/}

<div class="note-heading bookmark" markdown="span">Pro tip</div>

Use `markdown="span"` on the `note-heading` element if smart quotes need to be rendered.

{::nomarkdown}
</aside>
{:/}

#### General 

{::nomarkdown}
<aside class="message memo" role="note">
{:/}

<div class="note-heading information">Note</div>

Use `markdown="span"` on the `note-heading` element if smart quotes need to be rendered.

{::nomarkdown}
</aside>
{:/}

<hr class="border-rule" />