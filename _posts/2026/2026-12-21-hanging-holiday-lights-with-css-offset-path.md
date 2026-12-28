---
layout: post
title: "Hanging holiday lights with CSS offset-path"
description: "I wanted a string of lights sagging between two nails, with no positioning math. offset-path, a custom property, and CSS trig functions did it."
image: img/posts/sunset-home-office-min.jpg
tags: [CSS]
comments: true
views:
  ga4: 386
last_modified_at:
---

Let's say you want to show a string of festive holiday lights with each bulb twinkling on its own schedule. Back in the day we used to position every bulb by hand, or write some JavaScript that does the curve math and sets `top` and `left` for each one.

CSS does the whole thing now. You describe the curve once and each bulb says how far along it sits.

<div class="embed">
  <p class="codepen" data-height="450" data-pen-title="Holiday String Lights with Motion Paths" data-default-tab="result" data-slug-hash="vEmvjvx" data-user="AllThingsSmitty" style="height: 450px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
    <span>See the Pen <a href="https://codepen.io/AllThingsSmitty/pen/vEmvjvx">
    Holiday String Lights with Motion Paths</a> by Matt Smith (<a href="https://codepen.io/AllThingsSmitty">@AllThingsSmitty</a>)
    on <a href="https://codepen.io">CodePen</a>.</span>
  </p>
  <script async src="https://public.codepenassets.com/embed/index.js"></script>
</div>

## The markup

Sixteen bulbs, each with an index:

```html
<div class="wire">
  <div class="bulb" style="--i:0"></div>
  <div class="bulb" style="--i:1"></div>
  <div class="bulb" style="--i:2"></div>
  <!-- ...through --i:15 -->
</div>
```

That `--i` is the only thing that differs between bulbs. Position, color, and timing all come from it.

## The curve

The path's coordinates are measured from the bulb's containing block, so the wrapper needs to be positioned and have a fixed size:

```css
.wire {
  height: 220px;
  position: relative;
  width: 900px;
}
```

Then the bulbs:

```css
.bulb {
  offset-path: path("M 40,20 Q 450,190 860,20");
  offset-distance: calc(4% + var(--i) * 92% / 15);
  offset-rotate: 0deg;
  position: absolute;
}
```

`offset-path` takes an SVG path. This one starts at a left nail at `(40, 20)`, sags toward a control point at `(450, 190)`, and ends at a right nail at `(860, 20)`. It's a single quadratic curve.

`offset-distance` is how far along that path the element sits, as a percentage. Bulb 0 lands at 4%, bulb 15 at 96%, and the rest spread evenly between. Because it's distance is along the curve and not horizontal position, the spacing stays even where the wire gets steep.

`offset-rotate` defaults to `auto`, which turns the element to follow the path's direction. That would tip every bulb sideways. Setting it to `0deg` keeps them hanging upright.

Every bulb uses the same string path, so they all land on the same curve. If you want a deeper sag, just change the control point once.

## Making it look less mechanical

Sixteen identical bulbs on a perfectly even timer looks like a loading spinner. I wanted it to feel random without writing random numbers by hand.

I used CSS `sin()` to calculate the index:

```css
.bulb {
  animation: twinkle 2.4s ease-in-out infinite;
  animation-delay: calc(sin(var(--i) * 137.5deg) * 1.2s);
  color: hsl(calc(var(--i) * 41) 85% 55%);
  transform:
    translate(-50%, -20%)
    rotate(calc(sin(var(--i) * 137.5deg) * 4deg));
}
```

137.5 degrees is the golden angle. Multiply it by each index and take the sine, and you get values between -1 and 1 that don't fall into a visible pattern. Neighboring bulbs end up with unrelated delays.

I reused the same number for two things: a delay of up to 1.2 seconds either way, and a tilt of up to 4 degrees. A negative delay starts the animation partway through, so some bulbs are already mid-twinkle when the demo loads.

The hue is `--i * 41`. Sixteen steps of 41 degrees go past a full turn of the color wheel, so neighbors look very different and no two bulbs share a color.

The `transform` here doesn't fight with the path. The offset position is applied first and `transform` adjusts from there. I used it to center the bulb on the wire and give it the tilt.

## The glow

```css
@keyframes twinkle {
  0%,
  100% {
    filter: drop-shadow(0 0 7px currentColor) drop-shadow(0 0 2px #fff);
    opacity: 1;
  }

  50% {
    filter: drop-shadow(0 0 2px currentColor);
    opacity: 0.4;
  }
}
```

The bulb's `background-color` is `currentColor`, so setting `color` once gives you the bulb and the glow. A `drop-shadow` filter traces what's actually painted, and stacking two gives you a colored glow with a white core.

The socket is a pseudo-element, so the markup stays empty:

```css
.bulb {
  &::before {
    background-color: #2a2a2a;
    border-radius: 2px;
    content: "";
    height: 6px;
    left: 50%;
    position: absolute;
    top: -4px;
    translate: -50% 0;
    width: 8px;
  }
}
```

The bulb shape itself is a `border-radius` with different horizontal and vertical values, `border-radius: 50% 50% 50% 50% / 35% 35% 65% 65%`, to give it a classic pointed light shape instead of a plain oval.

If someone asks for less motion, the lights stay on but don't flicker:

```css
@media (prefers-reduced-motion: reduce) {
  .bulb {
    animation: none;
    filter: drop-shadow(0 0 5px currentColor);
    opacity: 0.9;
  }
}
```

## Browser support

`offset-path` and [`sin()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/sin){:target="_blank"}{:rel="noopener noreferrer"} in `calc()` work in current versions of Chrome, Edge, Firefox, and Safari. I wrote the demo with nesting, so use flat selectors if you need to support older browsers.

## Keep in mind

- [`offset-path`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/offset-path){:target="_blank"}{:rel="noopener noreferrer"} doesn't draw anything. The wire is invisible and only the bulbs follow it. If you want a visible string, draw an SVG `<path>` with the same `d` value. You'll have the curve in two places, so keep them in sync.
- The path is in pixels, not percentages. If the container shrinks on a small screen, the curve doesn't shrink with it, and the bulbs hang off the edge. For something responsive, scale the whole `.wire` or swap the path inside a media query.
- A positive `animation-delay` means that bulb sits in its default state until the delay runs out. Here that means about half the bulbs sit unlit for up to 1.2 seconds on load. If that bothers you, add `animation-fill-mode: backwards` so the first keyframe applies during the wait.

If you're computing positions in JavaScript only so elements land on a curve, try `offset-path` first. You write the curve once, and each element only needs to know where it is along it.

Happy holidays.
