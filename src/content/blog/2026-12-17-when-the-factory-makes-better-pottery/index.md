---
title: "When the Factory Makes Better Pottery"
date: "2026-12-17T12:00:00.000Z"
path: "/blog/2026/12/17/when-the-factory-makes-better-pottery/"
description: "Speed without a system leads to frustration and bottlenecks. While software development is at an inflection point, it's not without precedents we can learn from."
ogImage: "./og-image.png"
draft: false
---

In the summer of 2023, I had my first "wait, this just did a couple weeks' worth of work in a few hours" moment with AI.

I'd been using AI tools for a while before that, mostly as a powerful autocomplete, a small code generator, and a way to look up API references less often or find where something was in the codebase. A helpful tool. A speed boost but nothing critical to my workflow. As time progressed, the models and tooling just got good enough to handle a real implementation end-to-end.

But it wasn't without faults. You could type a prompt, hit run, and wait to see whether you were getting something solid, something massively over-engineered, or something straight-up wrong.

The loudest critics of AI focus on these exact failures. And to be sure, there's some validity to their claims. AI can still confidently get things wrong, over-engineer things, and introduce weird patterns (to name a few things). The AI skeptics will usually agree that AI can make development fast, just without the quality that separates well-crafted software from slop.

## Better Tools, Same Chaos

In the late 1700s, firing English pottery was a gamble. The temperature inside a kiln was [difficult to control and even harder to measure](https://www.britishceramicsbiennial.com/app/uploads/2021/08/Alchemy-Metamorphis-.pdf#page=32).

<div class="kiln-section">
  <figure>
    <img src="./bottle-kiln.jpg" alt="Brick bottle kiln at the Gladstone Pottery Museum" />
    <figcaption>Bottle kiln at the Gladstone Pottery Museum<sup id="kiln-credit-ref"><a href="#kiln-credit" aria-label="Footnote 1: photo credit">1</a></sup></figcaption>
  </figure>
  <p>Pottery ovens went from crude turf-and-wood fire kilns, to coal-fired bottle ovens, and more sophisticated processes like using protective boxes called saggars that protected the pottery from the flames, soot, and chemical fumes that were a by-product of the higher temperatures. Each jump provided opportunities to make more sophisticated crafts, yet there was still a lack of deterministic outputs (sound familiar?).</p>
  <p>Even with these new kilns and saggars, potters still struggled with inconsistent firing. An invention known as the <a href="https://royalsociety.org/blog/2023/03/degrees-wedgwood/">pyrometer</a> used small pieces of clay that shrank when fired. This gave potters a more repeatable way of gauging kiln temperature.</p>
</div>

<style>
.prose .kiln-section {
  display: flow-root;
  margin-block: 1.25rem;
  text-align: left;
}
.prose .kiln-section p { margin: 0; }
.prose .kiln-section p + p { margin-top: 1rem; }
.prose .kiln-section figure { float: right; width: calc((100% - 1rem) / 3); margin: 0 0 0.75rem 1rem; }
.prose .kiln-section img { display: block; width: 100%; height: auto; margin: 0; }
.prose .kiln-section figcaption { margin-top: 0.5rem; font-size: 0.875rem; line-height: 1.35; }
@media (max-width: 34rem) {
  .prose .kiln-section { display: flex; flex-direction: column; }
  .prose .kiln-section figure { order: 1; width: min(100%, 10rem); margin: 1rem 0 0; }
}
</style>

## Making Consistency a Property of the System

The inventor of this pyrometer was Josiah Wedgwood. He was known not just for the pyrometer, but as someone who industrialized (or effectively automated) much of the craft of pottery. The items he made earned a reputation for their quality.

But technology alone wasn't what led to his reputation. He was meticulous about a rigid, repeatable process. In 1769, he wrote to his business partner, Thomas Bentley, that his goal was to "make such machines of the men as cannot err."

While this sounds harsh (and to be clear his factory floor sounded extremely rigid), his goal was consistency. Instead of letting a single potter make an entire piece from wet clay to kiln, Wedgwood structured the work into narrow, verifiable steps (similar to [Escoffier in the kitchen](https://ryanlanciaux.com/blog/2026/09/06/you-dont-need-better-agents-you-need-a-better-agent-strategy/)). He implemented things like standardized molds, gauges, and handoffs at every stage in the process.

Quality stopped being an individual effort and became a property of the system.

## Building the Machinery Around AI

This same shift in software is what separates a team that's speeding up from teams spending more time reviewing and cleaning up after their agents than shipping. Building a system that ensures quality is key.

A lot of the conversation around AI is still about how fast you can ship. "Look how many PRs I opened." Speed without a system to support it just leads to frustration. Like pottery before the pyrometer, sometimes you'll get amazing results, sometimes you'll get failure, and you have no reliable way to predict which one is coming out of the kiln.

Take Shopify for example. They went from [their CEO warning about "slop grenades"](https://www.inc.com/dan-schawbel/slop-grenade-shopify-ceo/91409879) to merging far more PRs with few serious incidents.

<div class="embed-left">
<blockquote class="twitter-tweet" data-align="left"><a href="https://x.com/jmwind/status/2133007274528379291">View Jean-Michel Lemieux's Shopify chart on X</a></blockquote>
</div>

<style>
.prose .embed-left .twitter-tweet { margin-inline: 0 !important; float: none !important; }
</style>

As their engineering team wrote when [introducing Roast](https://shopify.engineering/introducing-roast): "Non-determinism is the enemy of reliability." Instead of letting an agent have free rein in the codebase, they wrapped it in structured workflows, guardrails, and verification at each stage.

While you may not need a workflow runner like Shopify, your team can likely benefit from things that make agents more effective (you can [read more about this here](https://ryanlanciaux.com/blog/2026/10/22/take-the-how-out-of-your-prompts/)):

- **A strict codebase:** Linting, strict types, import boundaries, and a design system.
- **Good examples:** Clean patterns and no misleading comments to mimic.
- **Deterministic checks:** Automated verification so the model is not grading its own work.

## Better Work, Not Just Faster Work

Wedgwood didn't become famous for his speed alone. He became famous for the extreme quality and detail of the craft displayed in his work. As the factory scaled up, the quality held up.

We are at a similar place in software. The lesson applies to both humans and agents writing the code. Relying on developer heroics, willpower, hoping for the best, or code reviews is fragile. It doesn't survive scale and velocity.

Automation doesn't have to turn the craft into slop. Instead, with more automation, we should be increasing the quality bar.

<ol>
  <li id="kiln-credit"><small>By MartynDavies - Own work, <a href="https://creativecommons.org/licenses/by-sa/3.0/">CC BY-SA 3.0</a>, <a href="https://commons.wikimedia.org/wiki/Special:Redirect/page/28140612">https://commons.wikimedia.org/wiki/Special:Redirect/page/28140612</a> <a href="#kiln-credit-ref" aria-label="Return to photo caption">↩</a></small></li>
</ol>

<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>
<script>
  document.addEventListener("astro:page-load", () => {
    window.twttr?.widgets?.load()
  })
</script>
