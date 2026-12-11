---
title: "Patrick - What if your SVG could take arguments?"
notion_id: 43354f1c-7d23-81d6-b8e4-ea85f1f20ced
notion_url: https://app.notion.com/p/Patrick-What-if-your-SVG-could-take-arguments-43354f1c7d2381d6b8e4ea85f1f20ced
last_edited: 2026-12-11T13:38:00.000Z
source_url: https://patrickbrosset.com/articles/2026-12-07-what-if-your-svg-could-take-arguments/
tags: ["English", "SVG", "Web Development", "Frontend", "CSS", "UX", "Article", "Patrick Brosset"]
---
![image](https://patrickbrosset.com/assets/link-params.avif)

SVG is really cool and can be styled by using CSS. At least, up to a point. When you want to display your SVG by using it as the source of an `<img>` tag, or as the URL of a CSS `background-image` property, your styling options become severely limited. Suddenly, your SVG is a black box, a static image which you can't style anymore.

But what if that wasn't the case anymore? What if your SVG, no matter how it's being used, could accept arguments from the outside?

With [link parameters](https://web-platform-dx.github.io/web-features-explorer/features/link-parameters/), you can!

## What are link parameters?

Link parameters unlock something we've wanted to do for a long time. Imagine the following situation:

Your designer gives you a really nice image to display on your site. You have the image as an SVG file and, to display it, you have several options. The most obvious one is to just use an `<img>` tag with the SVG file as the source, so you do that and it works great.

Later, your designer asks you to change the main site color. So, you update the value of your `--main-color` CSS variable and, while the rest of the site reflects the change, you realize that the image doesn't. That's because the same main color is also hardcoded in the SVG file itself, and you now need to make the change in two places instead of one.

That might be fine as an isolated event, but what if your site can be customized by your users or by applying different themes? How do you ensure that the SVG image stays in sync with the rest of the site?

The solution depends on your use case:

- You could duplicate the image and hardcode each possible color in different image files.
- Or you could embed the entire SVG code in the HTML directly. No image tag anymore and the same `--main-color` variable can be used to style the SVG elements directly.

But what if you really wanted to use an `<img>` tag?

That's where link parameters come in. With link parameters, you don't need to change the way your SVG file is embedded on the site just because you want to style it. You can display it as an `<img>` tag or a `background-image`, and still customize it from CSS.

The link parameters feature consists of three mechanisms which allow you to pass any parameter you want to the CSS inside of an external SVG resource. The three mechanisms are:

1. The [`link-parameters`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/link-parameters) CSS property, which is the most obvious one.
2. There's also the [`param()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/param#using_param_with_background-image_property)[ modifier](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/param#using_param_with_background-image_property) for the `url()` CSS function.
3. And finally, the `#:~:param(…)` URL fragment.

## Browser support

Link parameters are coming to all major browser engines:

- Firefox has [early support](https://bugzilla.mozilla.org/show_bug.cgi?id=2022783) in Nightly. Nightly still uses an older syntax, with a comma instead of a colon: `param(--icon-color, red)`. The examples in this article use the new colon syntax, which Chromium Canary supports.
- WebKit is [working on it](https://github.com/WebKit/WebKit/pull/82432).
- For Chromium, my colleague Rahul Singh on the Edge team is [working on it too](https://chromium-review.googlesource.com/c/chromium/src/+/8281546). In fact, you can already use the feature locally for testing:

Given the above, you might think it's a bit too early to start using link parameters in production, and you're right, but you can still experiment with them and prepare your code for when broader support becomes available. Also, some of the simple cases can already work today with workarounds:

- Check out Kizu's [Passing Data into SVG: Linked Parameters Workaround](https://kizu.dev/svg-linked-parameters-workaround/) article for a way to pass data into SVGs through its dimensions.
- For plain color changes, a CSS `mask` can work too and is pretty simple.

Now let's review a few use cases.

Before we do, note that your browser doesn't support link parameters, so the demos below won't work properly.

## The most common use case: passing colors

In [What's missing from SVG](https://patrickbrosset.com/articles/2026-06-22-whats-missing-from-svg/), styling and theming external SVG assets was the most common thing that developers wanted to do, especially to set theme colors or pass the value of the `currentColor` CSS keyword. So, let's see this in action first.

We'll use this SVG image:

![image](https://patrickbrosset.com/assets/themable-p.svg)

It's embedded in this article by using this HTML code:

```plain text
<img src="/assets/themable-p.svg" alt="The letter P">
```

And the SVG code itself looks like this:

```plain text
<svg width="19mm" height="19mm" viewBox="-2 -2 23 23" xmlns="http://www.w3.org/2000/svg">
  <style>
    path {
      fill: env(--fill-color, #f06);
      stroke: env(--stroke-color, rgb(21, 115, 191));
      stroke-width: 1;
    }</style>
  <path d="... removed for brevity ..." />
</svg>
```

The SVG file contains a `<style>` block which defines the default fill and stroke colors for the path, but also allows these colors to be overridden by using a couple of environment variables: `--fill-color` and `--stroke-color`. The [`env()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/env)[ CSS function](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/env) is not new. It was introduced several years ago to allow different devices to provide device-specific values for certain CSS properties.

Right now, these environment variables do nothing, and the default colors are used.

Now, let's actually use the new `link-parameters` CSS property from the HTML code:

```plain text
<style>
  .themed-img {
    link-parameters:
      param(--fill-color: peachpuff),
      param(--stroke-color: coral);
  }</style>
<img class="themed-img" src="/assets/themable-p.svg" alt="The letter P">
```

And here is the result:

One single SVG, infinite combinations. Each P below uses the exact same image file, with different fill and stroke parameters:

## Using link parameters for easy-to-use sprite sheets

Link parameters aren't limited to colors and you can pass any parameter down to the SVG, as long as you can use it in CSS.

With this in mind, let's take a look at another use case which [my colleague Kevin Babbit came up with](https://bsky.app/profile/kevinbcmu.bsky.social/post/3n3uhj5fqec2e). Here's [Kevin's full demo](https://microsoftedge.github.io/Demos/css-linked-parameters/sprite-sheet/) if you'd rather play with it directly.

Here's the use case: you create an SVG file which contains all the icons for your web app, like a sprite sheet would. These icons are aligned on a grid within the SVG, like this:

![image](https://microsoftedge.github.io/Demos/css-linked-parameters/sprite-sheet/sprite.svg)

But you give your SVG some special powers:

```plain text
<svg xmlns="http://www.w3.org/2000/svg"
     width="240" height="144" viewBox="0 0 240 144">
  <view id="icon" viewBox="0 0 24 24"/>
  <style>
    :root {
      --icon-index: clamp(0, round(down, env(--icon-index, 0), 1), 53);
      --column: mod(var(--icon-index), 10);
      --row: round(down, calc(var(--icon-index) / 10), 1);
    }
    #icons {
      transform: translate(
        calc(var(--column) * -24px),
        calc(var(--row) * -24px)
      );
    }</style>
  <g id="icons">
    <path d="..."/>
    <path d="..."/>
    ...
  </g>
</svg>
```

There are a few things to understand about the code here, so let's take them one by one:

1. The full SVG image is 240px ⨉ 144px, which corresponds to its 10 ⨉ 6 grid of 24px ⨉ 24px icons:
2. The SVG contains a `<view>` element with an `id` of "icon" and a `viewBox` that corresponds to the size of a single icon:
3. The CSS code in the SVG expects a single environment variable, `--icon-index`, which determines which icon to display from the grid, from the top left corner, going down row by row. This index is then converted into a row and column offset using some math functions in CSS:
4. Then, the `<g id="icons">` element is translated so that the selected icon appears within the view, based on the computed row and column:
5. And now the trick is to display only that view by passing its ID when using the SVG's URL: `/sprite.svg#icon`.
6. Finally, you can set the value of the `--icon-index` environment variable to control which icon is displayed:

And just for fun, let's turn the sprite sheet into a slot machine. Registering `--icon-index` as an integer with `@property` lets us animate it through all 54 icons. Each reel uses the same SVG, but with a different color, speed, and starting point. The middle reel runs backwards.

## Customizable weather forecast icons

Why stop at colors and positions? Link parameters let you pass anything to the CSS inside your SVG. So, here's an idea: a single image for a given weather condition, and a set of parameters to customize it for the forecast.

Here, for instance, you get to choose whether it rains or snows, and how hard:

![image](https://patrickbrosset.com/assets/weather-precipitation.svg)

Intensity:
    Precipitation

And with this one, you get to decide how cloudy the sky is:

![image](https://patrickbrosset.com/assets/weather-clouds.svg)

Cloud cover:

## A variable illustration

Variable fonts let you customize weight, width, and other attributes with a single font file. Link parameters makes this possible for images too.

This landscape is one SVG file with four axes. The arguments are used to change things like how many trees grow, what shape they have, what time of day it is, and how much detail you get:

![image](https://patrickbrosset.com/assets/variable-illustration.svg)

Density (number of trees):
    Shape (sharp to soft):
    Mood (day to night):
    Detail (flat to rich):

## A fun scroll progress indicator

I thought, what else can we pass from the CSS on the page down to the embedded SVG? Hover state came to mind, sibling-index, container query sizes, but then I thought: scroll position! CSS knows about your scroll position, that's how scroll-drive animations work.

So, I built a fun scroll progress indicator demo where the further down you scroll, the more the little guy on the side of the page falls towards the black hole:

![image](https://patrickbrosset.com/assets/falling.avif)

This demo isn't embedded in this page, follow this link to see it in action:

[Falling down the page - A scrolling indicator](https://patrickbrosset.com/lab/falling-scroll-progress/)

## Other use cases?

Link parameters are so cool, I can't wait to see what you unlock with this feature. You could make an SVG so customizable that it could literally display anything. Of course, going too far, as with any powerful feature, has its downsides. With SVG, one of them is file size. So, consider the trade-offs carefully when adding a lot of complexity to your SVGs.

That's it for today. Here are a few resources that will be helpful to you:

- [Feature description and browser support info](https://web-platform-dx.github.io/web-features-explorer/features/link-parameters/).
- MDN docs: [link-parameters](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/link-parameters) and [param()](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/param).
- [Specification](https://drafts.csswg.org/css-link-params-1/).
- [Passing Data into SVG: Linked Parameters Workaround](https://kizu.dev/svg-linked-parameters-workaround/), by Roman Komarov (kizu), about techniques that work today.

Thanks to Roman Komarov for [his feedback](https://front-end.social/@kizu/117750192579544030) on this article.
