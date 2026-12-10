---
title: "Contemporary Web Architecture Guidance - Infrequently Noted"
notion_id: 43254f1c-7d23-81c7-a827-dc75d3748d62
notion_url: https://app.notion.com/p/Contemporary-Web-Architecture-Guidance-Infrequently-Noted-43254f1c7d2381c7a827dc75d3748d62
last_edited: 2026-12-10T12:56:00.000Z
source_url: https://infrequently.org/2026/12/contemporary-web-architecture-guidance
tags: ["Article", "Guide", "The Valuable Dev", "English", "Web Development", "System Design / Software Architecture", "Performance", "Project Management"]
---
### Part 1: New Projects

[Video](https://conffab.com/presentation/performance-war-stories/) and [slides](https://talks.infrequently.org/2026/11/perfnow/present/talk/1.html) of my war stories from [`performance.now()`](https://perfnow.nl/) are up. For reasons covered in the talk, it's challenging to publicly discuss the disasters that have been crossing my desk on a weekly basis for the past decade.

#### Contents

- [Performance is a Function of Mastery](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#performance-is-a-function-of-mastery)
- ["It's dangerous to go alone! Take this."](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#%22it%27s-dangerous-to-go-alone!-take-this.%22)
- [Notes for Managers](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#notes-for-managers)

The unceasing parade of failure has systemic root causes. False stories, [propagated through wilful ignorance](https://infrequently.org/2023/02/the-market-for-lemons/) and [the quasi-religion of frameworkism,](https://infrequently.org/2024/11/if-not-react-then-what/) have encouraged intellectual surrender by engineers and managers, leaving them without a working model of their systems — or even a firm grasp of who they're building for.[1](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#fn-blameful-postmortem-1) Vanishingly few achieve performance that [delivers accelerating returns,](https://performanceobserver.dev/talks/performance-plateau/) instead toiling endlessly to keep endemically disastrous performance from becoming so acute that experiences succumb to asphyxiation by JavaScript.

Just among Microsoft's products, the damage I've witnessed is staggering. A chance to talk about representative examples from more than 100 engagements was cathartic. But could it be more than splenetic venting? Could we derive more than shock at the state of things?

Serendipitously, my colleague [Patrick](https://patrickbrosset.com/) asked about high-level recommendations we can give to teams starting fresh. This post is an attempt at that list. A follow-up will cover mental models and approaches for teams saddled with legacy (React/SPA) stacks.

## [Performance is a Function of Mastery](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#performance-is-a-function-of-mastery)

The single most important lesson I can share is that quality is embodied in the cross-cutting, global attributes of a product. Performance, security, reliability, and accessibility are not features, but evidence of _how_ you choose to build. Quality — including performance — comes from mastery of systems in service of well-understood goals.

Teams whose products exhibit poor performance are, in a very real sense, not in control. The systems they've agglomerated behave in ways they have not understood, with consequences they cannot not predict. The most common root cause is a deficit of market and system comprehension among leadership. Decision-makers confused about the needs of users are more likely to adopt systems that cannot meet them.[2](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#fn-counter-example-2)

The goal of all performance remediation, then, is to arm teams with the statistical methods and [technical grounding](https://www.youtube.com/watch?v=K2QHdgAKP-s) to master the complexity of their systems and environment. Mastery can be achieved from both directions: increasing management capacity to exhibit [requisite variety](https://en.wikipedia.org/wiki/Variety_(cybernetics)), and reducing system complexity to fit within existing management capabilities. The latter reduces the need to build additional, expensive management systems and almost always proves to be faster, cheaper, and more sustainable.

## [_"It's dangerous to go alone! Take this."_](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#%22it%27s-dangerous-to-go-alone!-take-this.%22)

When [working with teams to remediate site performance issues,](https://infrequently.org/2022/05/performance-management-maturity/) it isn't enough to nurse a user experience back to health. Durable fixes build understanding of the relationship between tech choices and real-world results. Deeper insight leads to guard rails that prevent systems from spinning out of control. Performance remediation, therefore, focuses on jointly learning about the product's users and constraints. The only surefire shortcut is to reach for simpler tools first, leaving less complexity to master.

In practice, this mean focusing on efficient HTML and CSS, rather than fixating on JavaScript frameworks. Teams starting fresh have many advantages. Chief among them is the opportunity to avoid common errors:

1. **Default to MPA architecture.**
2. **Respect the **[**rule of Least Client-Side Complexity**](https://infrequently.org/2024/11/if-not-react-then-what/#the-rule-of-least-client-side-complexity)**.**
3. **Run bake offs.**
4. **Assume contemporary browsers and worst-case hardware.**
5. **Adopt **_**"start fast, stay fast"**_** management discipline.**
6. **Ask **_**"would an imagemap be smaller?"**_
7. **Enumerate critical user journeys, then automate.**
8. **Identify the marginal device and network.**
9. **Budget for embedding.**
10. **Quality requires a learning culture.**
11. **Hire for platform knowledge.**

The role of culture cannot be overstated. Web products are easy to degrade through a lack of knowledge and care. The antidote is curiosity and a desire to learn more about how the system really works. Building an environment that rewards learning through deep investigations, continuous improvements in aggregate metrics, and side-by-side comparisons with competitors is never a one-off action.

## [Notes for Managers](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#notes-for-managers)

Delivering consistently requires managers that are willing to develop fluency in the details of the systems and come along on the journey to characterise (and learn to manage) the important system attributes.

Much of what ails frontend is downstream of managers that have disavowed the function of managing product quality. So let me be very, _very_ concrete for readers short on time and long on responsibility.

Teams and products are set up to fail until the following are in place:

- MPA and Progressive Enhancement as default architecture, _codified in official policy._
- A tone-at-the-top commitment to evidence as the basis for technical decision-making.
- Latency goals for LCP and INP that are _stricter_ than Google's site-wide P75 targets. Management review processes should focus on P90/P95 data and targets.[9](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#fn-legibility-9)
- An explicit network and device target.
- Bench automation to allow teams to quickly judge progress in lab scenarios towards hitting those targets on those (emulated) devices.
- Real-world metrics collection to provide a triangulated view of product health from the current user population and for experimental validation.
- Documented critical-user-journeys and regular bench testing to exercise the product across these flows, end-to-end, with latency characterised across full sessions.
- Official policies that encourage Tech Leads to run bake offs when considering new technologies, with objective metrics used to define "winners" from tech evaluations.
- Regular, senior-management sponsored reviews of product performance data.
- Regular application of the "smaller than a screenshot" test. Wire size targets for page load and follow-on interactions should be set and enforced on this basis.
- Hiring and promotion explicitly based on improving end-user experience _for the marginal user,_ as represented in the baseline device/network configuration that is regularly tested in your lab automation.

This is not a technology or framework checklist because successful teams cannot afford to outsource their thinking.

You should _absolutely_ reject React and Angular, but more for the incurious cultures they foster than for their (many) regrettable technical attributes. Learning to fear JavaScript bloat, favour markup-first development, and apply consistent gut-checks and evidence reviews will allow your team to replace them with something much more durable: understanding.

1. Scaled to industrial proportions, these toxic prescriptions have taken a stunning toll on products and teams I care about. Most of these engineers and managers adopted inappropriate stacks because they earnestly wanted to deliver good experiences, but were led down the primrose path by folks who knew better but dissembled about the limits of their tools.
2. For an example of how to do things _right_, check out [Matthew Somerville](https://dracos.co.uk/)'s talk from this year's FFConf ([video](https://youtu.be/4S0RLnOtqN4), [slides](https://dracos.co.uk/said/ffconf-2026/)):
3. Instead of treating the contingency of SPAs as a question to answer, the industry ran headlong into the complexity deep end without justification. [New tools](https://docs.google.com/presentation/d/1D-aeCaU4EXlIZRcwKa_pA9t9G73WdHEP2A5lQpECdVo/edit?usp=sharing) have finally allowed us to understand session depth across the broad web, and they show what performance investigators long suspected: _nearly all sessions are shallow_.[11](https://infrequently.org/2026/12/contemporary-web-architecture-guidance#fn-deadweight-launches-11)
4. This guidance is uncharacteristically categorical because the risks are so dire and the results have been so bad, for so long, that nuance is now irresponsible.
5. The appropriate level of concern about [the JS-heavy defaults](https://www.zachleat.com/web/site-generator-review/#client-javascript-baseline) of now-common tools like Next.js, Nuxt, and TanStack is _abject terror_.
6. One strong reason to favour markup-based approaches is the amount of magic browsers can do to reduce per-component costs in HTML and CSS in a progressively-enhanceable way; e.g., [`content-visibility`](https://web.dev/articles/content-visibility), [`contain`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/contain), and [Shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM) each provide platform-supported ways to encapsulate and elide style recalculation, layout, and paint in ways that bring us closer to the Platonic performance ideal of doing work proportional to what's on screen — and no more.
7. Consider these 50-ish bytes: `<a href="https://infrequently.org">Alex's blog</a>`
8. Microsoft's internal service is derived from a fork taken before the relatively recent re-licensing exercise that took place amidst a private equity sale.
9. If those acronyms don't mean anything to you, know that you are not in a good place to green-light _any_ architecture beyond the simplest possible option.
10. If the culture surrounding a tool encourages [ball hiding](https://www.zachleat.com/web/npm-audit-report/), we can understand that _milieu_ as being opposed to product quality.
11. A particularly pernicious version of the SPA delusion is the claim that _"it's fine to load a lot up-front because people launch the app once in the morning and don't close it again."_
