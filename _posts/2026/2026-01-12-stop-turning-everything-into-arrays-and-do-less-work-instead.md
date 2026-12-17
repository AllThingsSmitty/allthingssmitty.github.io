---
layout: post
title: "Stop turning everything into arrays (and do less work instead)"
description: "I kept chaining map, filter and slice on big arrays. Iterator helpers let you stop as soon as you have enough."
tags: [JavaScript]
comments: true
views:
  ga4: 13492
last_modified_at: 2026-12-17
---

Most front-end code processes data long before it ever hits the screen. We fetch a list, tweak it, trim it, repeat, and rarely stop to think about how much work that is.

For years, modern JavaScript has pushed us toward a familiar pattern:

```js
data
  .map(...)
  .filter(...)
  .slice(...)
  .map(...)
```

It reads well. It's also eager, allocates multiple arrays, and often does unnecessary work.

Iterator helpers are a native, lazy alternative. They help most with big datasets, streams, and UI logic.

## Arrays everywhere (and way more work than necessary)

Consider this UI scenario:

- You fetch a large dataset
- You filter it
- You take the first few results
- You render them

```js
const visibleItems = items
  .filter(isVisible)
  .map(transform)
  .slice(0, 10);
```

I've written this exact chain more times than I want to admit. Under the hood:

1. `filter` creates a new array
2. `map` creates another array
3. `slice` creates yet another array

Even if you only need 10 items, you might have processed thousands.

## So, what are iterator helpers?

Iterator helpers are chainable methods on iterator objects, not arrays.

That's easy to miss. Arrays don't magically gain these methods. You need an iterator from `values()`, `keys()`, `entries()`, or a generator first.

They let you do things like:

{::nomarkdown}
<div class="multi-column">
{:/}

- `map`
- `filter`
- `take`
- `drop`
- `flatMap`
- `find`, `some`, `every`
- `reduce`
- `toArray`

{::nomarkdown}
</div>
{:/}

Most of these helpers are lazy, meaning they only pull values as needed.

{::nomarkdown}
<aside class="message memo" role="note">
{:/}

<div class="note-heading information">Note</div>

`reduce` eagerly consumes the iterator, since it must see every value to produce a result.

{::nomarkdown}
</aside>
{:/}

Laziness means no intermediate arrays, and the pipeline stops as soon as it has what it needs.

## Lazy by default

Here's the same logic with iterator helpers:

```js
const visibleItems = items
  .values()
  .filter(isVisible)
  .map(transform)
  .take(10)
  .toArray();
```

So what actually changed here?

- `items.values()` gives you an iterator, not an array
- Each step runs only when the next value is requested
- Processing stops after 10 matches

## Where this helps

Raw speed isn't always the point. Mostly you just stop doing work nobody sees.

### Rendering large lists

If you're dealing with:

- Virtualized lists
- Infinite scrolling
- Large tables

Lazy iteration means you don't process items that never reach the screen:

```js
const visibleRows = data
  .values()
  .filter(isInViewport)
  .take(20)
  .map(renderRow)
  .toArray();
```

You render exactly what you need and nothing more.

### Streaming and async data

The helpers only exist on sync iterators for now. Async iterators don't have `filter` or `take` yet, but async generators still give you the same lazy behavior with a `for await` loop. That's a good fit for paginated APIs and streams:

```js
async function* fetchPages() {
  let page = 1;
  while (true) {
    const res = await fetch(`/api/items?page=${page++}`);
    if (!res.ok) return;

    const items = await res.json();
    if (items.length === 0) return;

    yield* items;
  }
}

const firstTen = [];

for await (const item of fetchPages()) {
  if (!isValid(item)) continue;

  firstTen.push(item);
  if (firstTen.length === 10) break;
}
```

Breaking out of the loop stops the generator, so no more pages get fetched. You still don't buffer entire responses.

{::nomarkdown}
<aside class="message highlight" role="note">
{:/}

<div class="note-heading bookmark">Ready for more?</div>

See how `await` works in loops and how to [structure async logic efficiently]({% post_url 2025-10-20-rethinking-async-loops-in-javascript %}).

{::nomarkdown}
</aside>
{:/}

### Cleaner data pipelines (without utility libraries)

Before iterator helpers, you probably pulled in a library for lazy pipelines. Now it's part of the language:

```js
const ids = users
  .values()
  .map(u => u.id)
  .filter(Boolean)
  .toArray();
```

No dependencies, and it's all native.

## Iterator helpers vs. array methods

{::nomarkdown}
<div class="table-container">
{:/}

| Array methods            | Iterator helpers      |
| ------------------------ | --------------------- |
| Eager                    | Lazy                  |
| Allocate new arrays      | Minimal allocations   |
| Always process all items | Can stop early        |
| Familiar                 | Slight learning curve |

{::nomarkdown}
</div>
{:/}

{::nomarkdown}
<aside class="message notification" role="note">
{:/}

<div class="note-heading pin">Rule of thumb</div>

If you don't need the whole array, don't create one.

{::nomarkdown}
</aside>
{:/}

## When *not* to use iterator helpers

They're not a replacement for arrays. Forcing them everywhere just makes code harder to read. They're a poor fit when:

- You need random access (`items[5]`)
- You rely heavily on array mutation
- Your data size is small and simplicity wins

## Gotchas

Iterator helpers behave differently than arrays in a few important ways.

{::nomarkdown}
<div class="table-container">
{:/}

| Gotcha                  | What it means                    | Why it matters                           |
| ----------------------- | -------------------------------- | ---------------------------------------- |
| One-shot iterators      | Once consumed, they're done      | You can't reuse the same pipeline twice  |
| Lazy execution          | Nothing runs until consumption   | Side effects may appear "missing"        |
| Sequential only         | No random access                 | Patterns like `items[5]` don't translate |
| Debugging consumes data | Logging can advance the iterator | `console.log` can change behavior        |

{::nomarkdown}
</div>
{:/}

{::nomarkdown}
<aside class="message notification" role="note">
{:/}

Think of iterators as **work that hasn't happened yet**, not data you already have.

{::nomarkdown}
</aside>
{:/}

## Browser support

Iterator helpers work in all current browsers and Node 22+. If you're targeting anything recent, you're fine.

## Doing less work on purpose

I used to turn everything into an array without thinking about it. Now I check whether I need the whole array first. If I don't, I use an iterator.