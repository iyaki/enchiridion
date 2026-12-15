---
title: "RFD 801 Technical Review at Oxide | Oxide"
notion_id: 43754f1c-7d23-81c9-984b-d93d83e899ba
notion_url: https://app.notion.com/p/RFD-801-Technical-Review-at-Oxide-Oxide-43754f1c7d2381c9984bd93d83e899ba
last_edited: 2026-12-15T18:16:00.000Z
source_url: https://rfd.shared.oxide.computer/rfd/0801
tags: ["English", "System Design / Software Architecture", "Code Review", "Collaboration", "Product Management", "Team Management", "Article", "Guide", "Oxide"]
---
> If you want to go fast, go alone; if you want to go far, go together.

— Proverb of unknown origin

At Oxide, we want to go far — which means doing so together: checking our
ideas with one another, across a spectrum of formality ranging from informal
review of an idea at its earliest stages, to commenting on an RFD, to reviewing
a block comment or architecture diagram, to poring over a schematic, to careful
line-by-line code review.

One important belief that we have at Oxide is the **primacy of our artifacts**.
Lest this seem self-evident: in an LLM age, it has become fashionable to decry
the artifact as being beneath (or beyond) human review.  We do not believe
this; we believe that the code matters — as do the schematic and the layout
and the supply chain and the logistics and everything else that’s involved in
delivering a world-beating product to our customers.

That said, we also have a wide range of artifacts that we create; for example,
a proto board, an internal service, a debugging tool, and a software prototype
all vary widely from one another — and these all together don’t begin to include
the artifacts that constitute the shipping product.

So there is not (and will not be) a single mechanism of review that captures
all of our endeavor. Rather, this RFD will elucidate what we are trying to
achieve with review, and guidance for how best to effect it.  This RFD will
resist being overly mechanical or pat: nuance and ambiguity abound, and we
ultimately remain guided by our values in why (and how) we do review.

## [Values in review](https://rfd.shared.oxide.computer/rfd/0801#_values_in_review)

Why do we seek and provide review of our work?  As with so many things, it’s
worth taking this apart in terms of our values — provided here in rough
priority order with respect to review.

### [Responsibility](https://rfd.shared.oxide.computer/rfd/0801#_responsibility)

At Oxide, we have a responsibility to the customers that depend on us.  This
means a responsibility for the artifacts that we create for them:  we owe it to
our customers and to ourselves to make sure that we have put forth our best
effort for their creation and correctness.  We also have a responsibility to
our future selves to create our artifacts in such a way that options are
neither unnecessarily foreclosed upon nor artificially preserved.

Review is an
essential expression of this responsibility, and it starts with
**self-review**: for any artifact, the responsible engineer owes it to
themselves and their reviewers to review it thoroughly on their own before
soliciting review from others.[[1](https://rfd.shared.oxide.computer/rfd/0801#_footnotedef_1)]

### [Teamwork](https://rfd.shared.oxide.computer/rfd/0801#_teamwork)

Review is also an expression of our teamwork — that none of us truly
endeavors alone.  Review allows us to share the cognitive load of the immediate
work and to clearly express that all of us together own the result.  While the
greatest expertise for a body of work can still be expected to lie with the
responsible engineer, review allows us to transcend single individuals when the
work needs to be supported or expanded upon.  Review helps this twofold:  not
just by getting reviewers exposure to work they might not have otherwise had,
but also by assuring that an artifact has the approachability necessary to
allow a team to stand behind it.  (That is, many review comments distill down
to a request for a better comment explaining the inner workings of a particular
mechanism!)

There are further, subtler ways that review bolsters teamwork. For example, by
way of reviewing the work of a peer, one’s _own_ engineering work is often
enhanced.  This can happen in direct ways (where the reviewer’s work directly
interfaces with the reviewed work), but indirect ones too:  the reviewer may
well draw inspiration from the code that they review, choosing to incorporate
particularly successful techniques or approaches into their own work.  More
generally, review is an important mechanism to spread and reinforce our
engineering norms:  it allows us to mentor and be mentored.

### [Rigor](https://rfd.shared.oxide.computer/rfd/0801#_rigor)

It may seem that the most obvious aspect of review is to catch mistakes, so it
might be surprising to find rigor ordered after responsibility and teamwork.
But the ordering is deliberate: if rigor trumped all, artifacts that are
provably correct would need no review.  Rigor might be ordered after
responsibility and teamwork, but it is no less important than that: it’s a very
important motivator for review, taking several forms.

In its most straightforward sense, rigor in review may reveal that the artifact
as constructed is incorrect.  That is, the review has found a defect — and has
done so when it was without customer consequence.

But rigor may reveal subtler issues, whereby the artifact might be correct as
constructed, but marginal in some important way.  Perhaps it has cliffy
performance attributes, becoming
[accidentally quadratic](https://accidentallyquadratic.tumblr.com/) under some
conditions or inputs.  Perhaps the change under review fixes an important
defect, but neglects a doppelganger elsewhere.  Perhaps there is a pre-existing
defect that has been spotted in the review.  Finally — and especially
important in an age of LLM assistance — perhaps the change as proposed is
unnecessarily complicated, making future change impossible or error prone.

All of these are important expressions of our rigor, assuring that we deliver
the best possible artifact.

### [Empathy](https://rfd.shared.oxide.computer/rfd/0801#_empathy)

Review is — by construction — a social act, and as such review is also an
expression of our empathy for one another.  Those doing work must do so with
empathy for reviewers, creating an artifact that is not only designed to be
executed, but also to be human-comprehensible:  to be read and to be
understood.  Further, it is our empathy for the reviewer that drives us to
extensive self-review, assuring that our reviewers are not tasked with
cognitive burden that we have not taken up ourselves.

Reviewers, in kind, are guided in part by empathy for the engineer doing
the work:  is the review comment helpful, or is the work merely not done
the way that we would do it? Is it reasonable to ask the responsible
engineer to make the requested changes or would those changes be out
of scope for their work?

Ultimately (and as outlined by [RFD 113](https://rfd.shared.oxide.computer/rfd/0113)), the determination of what
changes to make (or not) is left to the responsible engineer — but it’s
important that both reviewer and responsible engineer each have empathy for the
other’s perspective.

### [Versatility and Curiosity](https://rfd.shared.oxide.computer/rfd/0801#_versatility_and_curiosity)

We often review — or are called upon to review work — that is not exactly in
our domain of expertise.  These reviews can be time consuming, but they are
healthy for our versatility — and they stoke our curiosity.  A review in a new
domain is an opportunity to expand ourselves as technologists, and learn how
something works!

## [Factors for review](https://rfd.shared.oxide.computer/rfd/0801#_factors_for_review)

### [Complexity](https://rfd.shared.oxide.computer/rfd/0801#_complexity)

The mortal enemy of software engineering is complexity — and many of the
domain’s prominent practitioners have famously warned of its
perils.[[brooks]](https://rfd.shared.oxide.computer/rfd/0801#brooks)[[dijkstra]](https://rfd.shared.oxide.computer/rfd/0801#dijkstra)[[hickey]](https://rfd.shared.oxide.computer/rfd/0801#hickey)[[hoare]](https://rfd.shared.oxide.computer/rfd/0801#hoare)[[ousterhout]](https://rfd.shared.oxide.computer/rfd/0801#ousterhout)[[wirth]](https://rfd.shared.oxide.computer/rfd/0801#wirth)
When doing any review, an important factor — perhaps the prevailing factor — should be understanding the complexity, endeavoring to separate (in
[Brooks'](https://rfd.shared.oxide.computer/rfd/0801#brooks) famous parlance) the accidental from the essential.  Where
the complexity is essential (and much of it is!), it should be comprehensible;
where it is accidental, it should be reduced or removed.

Note that complexity becomes an especially important factor in the presence of
LLMs, which are often not incentivized to reduce it to its essence.[[cantrill]](https://speakerdeck.com/bcantrill/code-matters)
When and where LLMs are involved, self-review to reduce complexity is
especially important.

### [Comprehensibility](https://rfd.shared.oxide.computer/rfd/0801#_comprehensibility)

Concomitant with reviewing for complexity is reviewing for comprehensibility.
Explaining our systems — and otherwise structuring them so they are
comprehensible — acts as an important check on their complexity.  While
comprehensibility has always been an important aspect of our systems, in an
LLM age, it has taken on a new dimension and urgency:  human comprehensibility
is an important constraint on our work to assure that we do not become
dependent on LLMs to merely comprehend our own systems.  This, in turn, assures
that we do not drift beyond a complexity event horizon where our systems
develop such incomprehensible mass that they cannot be salvaged.
To be clear, comprehensibility does not presume or suppose that a single
human understands the entire system, but merely that an appropriately
motivated engineer _can_ develop an understanding by studying the artifact
and (especially) its _in situ_ commentary.

### [Risk](https://rfd.shared.oxide.computer/rfd/0801#_risk)

Risk varies across artifacts and within them: not all potential failures are
the same.  As reviewers, risk should be a factor not merely in terms of the
specific changes, but the domain of those changes:  if risk is higher, review
should be more involved.  Risk should be evaluated not only in terms of
correctness, but also reversibility:  what are the consequences if the change
is wrong or otherwise incomplete?  What will the failure modes be?  How will
they be debugged?  Are there other aspects that can mitigate any perceived
risk?

### [Robustness](https://rfd.shared.oxide.computer/rfd/0801#_robustness)

Robustness is more than correctness:  is the change implemented in a way
that will induce fragility?  How marginal is the design or implementation?
How are aberrant conditions handled?

### [Verifiability](https://rfd.shared.oxide.computer/rfd/0801#_verifiability)

One interesting upshot of LLM-aided engineering is that certain techniques of
verification that may have been conventionally too time-consuming to implement
have now become within reach.  These techniques include property-based
testing, model checking,
[oracle-based testing](https://en.wikipedia.org/wiki/Test_oracle),
formal program proving, etc.  Where these formalisms exist, they can
simplify some aspects of review with respect to correctness, and review
can focus on the verifiability itself — both in terms of its mechanism
and its adequacy.  While LLMs have made work in verifiability more
attainable, they have also exacerbated a tautological failure mode:  if a
single misunderstanding is present in both a generated artifact and its
generated verification, the fact that it’s verified may be reduced to
performative rigor.

## [Mechanisms of review](https://rfd.shared.oxide.computer/rfd/0801#_mechanisms_of_review)

### [Self-review](https://rfd.shared.oxide.computer/rfd/0801#_self_review)

The single most important review at Oxide is self-review.  LLMs can be very
useful here, especially as they can be explicitly instructed to review for
certain aspects (e.g., security vulnerabilities).  LLMs can be useful to
self-review even (or especially?) if LLMs were involved in artifact generation,
as they can be given context to inform looking for specific anti-patterns
(e.g., they can be given explicit instruction to
"[write it normal](https://github.com/hawkw/prompts/tree/main/skills/write-it-normal)").

On using LLMs in self-review, one cautionary note: when using LLMs to assist in
writing code, the responsible engineer will need to be especially mindful of
detailed self-review.  That is: there needs to be human eyeballs on
self-reviewed code; at no time can we put code up for review that no human has
read.

However it’s assisted, self-review remains our most important single review — always necessary, but (depending on artifact) often not sufficient.

### [RFD review](https://rfd.shared.oxide.computer/rfd/0801#_rfd_review)

RFDs can provide a helpful waystation on work to ask large questions
about approach.  Are we solving the right problem?  Is the approach
one that will minimize complexity?  What commitments about the future
does the work represent?  If this feedback can be given when a
body of work is still under discussion as an RFD, it is potentially much
more actionable than after an artifact has been developed.

### [Pair review](https://rfd.shared.oxide.computer/rfd/0801#_pair_review)

When working very closely with someone else, it can be helpful to review one
another’s work as the larger body unfolds.  This can be very productive,
but it should also be coupled with a shared desire to make the paired-upon
work decipherable to outsiders.  (That is, in extensive pair review,
there is a danger of ceasing to review for comprehensibility because there
exists so much shared context within the pair.)  Where pair review has
been used as part of a body of work, that should be made clear in any
PR.

### [Asynchronous review](https://rfd.shared.oxide.computer/rfd/0801#_asynchronous_review)

Most reviews are asynchronous:  reviewers are tagged, and review at their
leisure.  There are clear strengths to asynchronous reviews, as they allow
reviewers to spend as much time as they need, over whatever duration of time is
sensible.  Asynchronous review also demands that artifacts speak for
themselves: there is no talk track to asynchronous review.

There are drawbacks to this approach too, however:  asynchronous
reviews can pile up (that is, engineers can become buried in review), and the
review itself can be slowed by asynchronous iteration.
While asynchronous review is our most common mechanism of review (and is likely
to remain so), other mechanisms merit consideration.

### [Walkthrough review](https://rfd.shared.oxide.computer/rfd/0801#_walkthrough_review)

Less common today — though at one time the dominant paradigm for review — is a
synchronous walkthrough review.  On the one hand, there is a reason that the
world moved away from this kind of review:  finding a mutual time can be
difficult and the reviews themselves get an implicit (or explicit) time box
that may curtail some detailed exploration.

Still, this mechanism of review has advantages too.  For example, structuring a
walkthrough review necessitates the responsible engineer to structure
a narrative that is approachable to the reviewer.  And review
iteration is immediate:  questions can be answered — and potentially changes
made — live.  This style can be especially useful to comprehensibility:  when
the reviewer asks for more details on a particular aspect of the artifact, it’s
often a live indicator that a better comment is called for.

Finally, a walkthrough review can be most useful when the stakes are
highest — when there is little room for error.  And indeed, at Oxide,
schematic reviews have continued to use walkthrough reviews, to great
effect.

## [Review anti-patterns](https://rfd.shared.oxide.computer/rfd/0801#_review_anti_patterns)

### [LLM-authored review comments](https://rfd.shared.oxide.computer/rfd/0801#_llm_authored_review_comments)

LLMs can be extraordinarily powerful for review, but simply depositing the
comments of an LLM as comments of one’s own is a clear anti-pattern.  The
issue is not (merely) one of attribution — even if fully attributed, quoting
the review of a(nother) LLM is unhelpful because it puts work back on the
responsible engineer to know what is valid and what isn’t. If a reviewer wishes
to use an LLM to assist their own review, any LLM comments should themselves be
parsed, understood, verified etc. by the reviewer — and then rephrased in the
reviewer’s own voice.  This not only forces the reviewer to understand their
own comment, but forces them to use their own judgement to prioritize among LLM
findings.

### [LLM-authored code comments](https://rfd.shared.oxide.computer/rfd/0801#_llm_authored_code_comments)

Writing prose forces us to test our own thinking — and this is especially true
with respect to artifact comments:  writing the narrative around code
constitutes the first and most fundamental form of self-review.  Using an LLM
to write code comments deprives us of that self-review, while also making the
code harder for others to review: LLMs continue to have obvious (and
off-putting) tells in their prose.

### [Mis-sized review](https://rfd.shared.oxide.computer/rfd/0801#_mis_sized_review)

Sizing reviews — especially for involved work — can be tricky.  Bundle too
much together in a single review, and the reviewer becomes flooded; bundle too
little, and review seems to be a drip of unrelated (and potentially poorly
motivated) changes.  In this regard, granularity of review can feel like
granularity of repository in that the anti-patterns of the extremes are easier
to identify than the best practice.  Refactoring can make this quite a bit
worse, as the refactor alone may appear to be devoid of motivation.
Because the size of a review can vary so widely (and because personal
preferences for review also vary), it can be worth explicitly asking reviewers
for the desired granularity of review.

## [Review best practices](https://rfd.shared.oxide.computer/rfd/0801#_review_best_practices)

### [Big theory statements](https://rfd.shared.oxide.computer/rfd/0801#_big_theory_statements)

Comments that explain the theory of operation of a subsystem — so-called
"big theory statements" after some of its
[canonical historical examples](https://github.com/illumos/illumos-gate/blob/45a931d1dc0d5f5aa8a69c6300fb06acafc77078/usr/src/uts/common/os/rwlock.c#L43) — are extraordinarily helpful to reviewers.  Like comments themselves, these
big theory statements serve as both a form of self-review for the responsible
engineer and to greatly aid the reviewers in their comprehension.

### [Reviewer orientation](https://rfd.shared.oxide.computer/rfd/0801#_reviewer_orientation)

Even absent a theory of operation, it can be very valuable to have a guide that
orients the reviewer — especially if a change includes changes like
refactoring that will have an outsized effect on the size of the review.  It
can be helpful to guide reviewers to aspects that are riskiest (or conversely:
away from the least risky), and where there remain open questions if any.
Further, it can be helpful to indicate what review has already been done.  How
has self-review been performed?  Was pair review engaged?  What attention has
been given to verifiability?  As with so many things, this need for review
orientation has become more acute in an LLM age:  review sizes have gotten
indisputably larger — but also may be more likely to contain elements that
require less review.  Orienting the reviewer is essential.

## [Review guidance](https://rfd.shared.oxide.computer/rfd/0801#_review_guidance)

Ultimately, the scope and depth of reviews will depend on the nature of the
work, and one should expect and embrace ambiguity.  This ambiguity is
challenging when exploratory work transitions to become on a trajectory to
intersect the product.  At what point does the prototype work distill into
reviewed work that is shipping in the product? Indeed, this ambiguity itself
may merit a sort of meta review where we seek the guidance from peers about
what kind of review is required (especially if and as the role of a module or
subsystem has changed in prominence or criticality).

Even in the presence of such ambiguity, there is guidance that we can be
concrete about:

- The artifacts matter
- Self-review is always necessary
- We should strive for comprehensibility in our artifacts
- Reviews should focus on complexity — and the elimination of accidental complexity
- Review can be guided by verifiability
- Asynchronous review remains dominant, but is not the only way to review:
pair review and walkthrough review may both merit consideration
- Review is an expression of shared responsibility, not merely a check for correctness
- Both responsible engineer and reviewer should have empathy for the other:
reviewers should not be relied on to displace or lighten self-review,
and responsible engineers should not be expected to sort through machine-generated
feedback

To sum, consider Oxide’s values, be mindful of the factors of review, and be
open-minded with respect to mechanism.
And to the degree that LLMs have made it even faster to go alone, it is imperative
that we use review to assure that we go far, together.

## [External References](https://rfd.shared.oxide.computer/rfd/0801#_external_references)

- [brooks] Frederick P. Brooks, Jr., "No Silver Bullet — Essence and Accident in Software Engineering," _IEEE Computer_ (April 1987).
- [cantrill] Bryan Cantrill, [Code Matters: Reflections on Rust in the LLM Age](https://speakerdeck.com/bcantrill/code-matters), Rust NYC (October 2026).
- [dijkstra] Edsger W. Dijkstra, "The Humble Programmer" (1972 ACM Turing Award Lecture).
- [hickey] Rich Hickey, "Simple Made Easy," Strange Loop Conference (September 2011).
- [hoare] C.A.R. Hoare, "The Emperor’s Old Clothes" (1980 ACM Turing Award Lecture)
- [ousterhout] John K. Ousterhout, _A Philosophy of Software Design_ (2018).
- [RFD 113] Oxide Computer Company. [RFD 113 Engineering Determination](https://rfd.shared.oxide.computer/rfd/0113)
- [RFD 576] Oxide Computer Company. [RFD 576 Using LLMs at Oxide](https://rfd.shared.oxide.computer/rfd/0576)
- [wirth] Niklaus Wirth, "A Plea for Lean Software," _IEEE Computer_ (February 1995).
