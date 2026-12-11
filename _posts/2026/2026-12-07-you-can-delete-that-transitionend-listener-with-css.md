---
layout: post
title: "You can delete that transitionend listener with CSS"
description: "Fading a dialog in was easy. Fading it out needed JavaScript. @starting-style and allow-discrete can handle it now."
image: img/posts/sunset-home-office-min.jpg
tags: [CSS]
comments: true
---

Animating a dialog opening has always been the easy part. Closing it is where things got annoying.

Here's the version most of us ended up writing:

```js
function closeDialog() {
  dialog.classList.add('is-closing');

  dialog.addEventListener('transitionend', () => {
    dialog.classList.remove('is-closing');
    dialog.close();
  }, { once: true });
}
```

Add a class, wait for the animation to finish, then actually close the thing.

Then someone presses Escape, which closes the dialog immediately and skips all of it. So you add a `cancel` listener to intercept that. Then you realize the backdrop needs its own version of all that.

It's a lot of code for "fade out."

## Why exits never worked

Closing a dialog switches it to `display: none`, and `display` can't transition. There's no in-between value. The element is there, then it isn't.

Dialogs and popovers also live in the top layer, which sits above everything else on the page. The moment you close one, it leaves the top layer, so even if you could keep it visible for another 250ms, it would no longer be above everything else.

Two problems, and until recently the only fix was to keep the element around with JavaScript until the animation finished.

## What makes it work

CSS now handles both. It takes a few things working together:

```css
dialog {
  opacity: 0;
  transform: translateY(1rem);
  transition:
    opacity 0.25s ease,
    transform 0.25s ease,
    display 0.25s allow-discrete,
    overlay 0.25s allow-discrete;
}

dialog[open] {
  opacity: 1;
  transform: translateY(0);
}

@starting-style {
  dialog[open] {
    opacity: 0;
    transform: translateY(1rem);
  }
}
```

The base rule is the closed state, and `dialog[open]` is the open one. That part you already know.

`@starting-style` covers entry. When a dialog first appears, it has no previous style to transition from, so the browser just jumps to the open state. `@starting-style` tells it where to start instead.

`display` and `overlay` with `allow-discrete` cover exit. `allow-discrete` lets those properties take part in a transition even though they have no in-between values. In practice, the browser keeps the dialog rendered, and in the top layer, until the transition finishes. Then it flips to `display: none`.

The backdrop needs the same treatment, because it's a separate thing:

```css
dialog::backdrop {
  background-color: rgb(0 0 0 / 0);
  transition:
    background-color 0.25s ease,
    display 0.25s allow-discrete,
    overlay 0.25s allow-discrete;
}

dialog[open]::backdrop {
  background-color: rgb(0 0 0 / 0.5);
}

@starting-style {
  dialog[open]::backdrop {
    background-color: rgb(0 0 0 / 0);
  }
}
```

And the JavaScript is whatever it already was: `dialog.showModal()` and `dialog.close()`. No class to add, no event to wait for. Escape works because there's nothing to intercept.

<div class="embed">
  <p class="codepen" data-height="450" data-pen-title="Dialog Exit Animations" data-default-tab="result" data-slug-hash="JoWzeYg" data-user="AllThingsSmitty" data-token="cacaa134e6e524c528f92b8e489eecdb" style="height: 450px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
    <span>See the Pen <a href="https://codepen.io/AllThingsSmitty/pen/JoWzeYg/cacaa134e6e524c528f92b8e489eecdb">
    Dialog Exit Animations</a> by Matt Smith (<a href="https://codepen.io/AllThingsSmitty">@AllThingsSmitty</a>)
    on <a href="https://codepen.io">CodePen</a>.</span>
  </p>
  <script async src="https://public.codepenassets.com/embed/index.js"></script>
</div>

Close each dialog with its button and they look the same. Now press Escape. The CSS version fades out, and the JavaScript version just disappears. Turn on slow motion to see it more clearly.

## Same idea for popovers

Popovers work the same way, except you target `:popover-open` instead of `[open]`:

```css
[popover] {
  opacity: 0;
  transform: scale(0.95);
  transition:
    opacity 0.2s ease,
    transform 0.2s ease,
    display 0.2s allow-discrete,
    overlay 0.2s allow-discrete;
}

[popover]:popover-open {
  opacity: 1;
  transform: scale(1);
}

@starting-style {
  [popover]:popover-open {
    opacity: 0;
    transform: scale(0.95);
  }
}
```

Light dismiss, where a click outside closes the popover, goes through the same exit transition for free.

{::nomarkdown}
<aside class="message highlight" role="note">
{:/}

<div class="note-heading bookmark">The positioning half</div>

Placing a popover next to its trigger is a separate problem, and CSS handles that too: [CSS does your tooltip positioning now]({% post_url 2026-10-05-css-does-your-tooltip-positioning-now %}).

{::nomarkdown}
</aside>
{:/}

<div class="embed">
  <p class="codepen" data-height="450" data-pen-title="Popover Exit Animations" data-default-tab="result" data-slug-hash="gbmEQMm" data-user="AllThingsSmitty" data-token="7c797a29b91a4b1391a58125bd73d327" style="height: 450px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
    <span>See the Pen <a href="https://codepen.io/AllThingsSmitty/pen/gbmEQMm/7c797a29b91a4b1391a58125bd73d327">
    Popover Exit Animations</a> by Matt Smith (<a href="https://codepen.io/AllThingsSmitty">@AllThingsSmitty</a>)
    on <a href="https://codepen.io">CodePen</a>.</span>
  </p>
  <script async src="https://public.codepenassets.com/embed/index.js"></script>
</div>

Same dropdown idea as the tooltip post, now with an entry and exit animation. Both menus use the same CSS.

## Browser support

Entry is the easy part. [`@starting-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@starting-style){:target="_blank"}{:rel="noopener noreferrer"} works in current Chrome, Edge, Firefox, and Safari.

Exit is where it splits. Transitioning `display` with `allow-discrete` works in Chrome, Edge, and Safari. Firefox accepts [`allow-discrete`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transition-behavior){:target="_blank"}{:rel="noopener noreferrer"} but doesn't animate `display` with it yet, and `overlay` is Chromium-only. So Chrome and Edge get the full fade-out, and Firefox just closes the dialog. Safari has some of the pieces but not [`overlay`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overlay){:target="_blank"}{:rel="noopener noreferrer"}, so I'd expect the exit to look off there. Check the support tables for `allow-discrete` and `overlay` before you ship.

Nothing breaks anywhere. Some people just don't get the animation.

## Where it goes wrong

- Leave out one piece and nothing animates, and nothing tells you why. Miss `@starting-style` and you lose the entry. Miss `display` or `overlay` and you lose the exit.
- The `@starting-style` rule needs the same specificity as the rule it's modifying, and it has to come after it. Put it above, and the main rule wins.
- Respect `prefers-reduced-motion`. If someone has asked for less animation, give them none:

  ```css
  @media (prefers-reduced-motion: reduce) {
    dialog,
    dialog::backdrop,
    [popover] {
      transition: none;
    }
  }
  ```

## Here's my take

If you have a `setTimeout` or a `transitionend` listener whose only job is to wait for an animation before closing something, you can probably delete it, as long as an instant close is fine in browsers that don't support the exit yet.

That's the first thing I'd search for in an old codebase.