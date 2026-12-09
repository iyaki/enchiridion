---
title: "The PM’s second brain: How to cut through the AI noise and lead with context | Thoughtworks United States"
notion_id: 43054f1c-7d23-81f2-a5c5-fee22f768aa5
notion_url: https://app.notion.com/p/The-PM-s-second-brain-How-to-cut-through-the-AI-noise-and-lead-with-context-Thoughtworks-United-S-43054f1c7d2381f2a5c5fee22f768aa5
last_edited: 2026-12-08T20:53:00.000Z
source_url: https://www.thoughtworks.com/en-us/insights/blog/careers-at-thoughtworks/the-pms-second-brain-how-to-cut-through-the-ai-noise-and-lead-with-context
tags: ["Article", "Blog", "Thoughtworks", "English", "Product Management", "AI", "Collaboration", "Team Management", "Coaching"]
---
Published: December 01, 2026

#### **The age of information overload**

AI's progress has made all of us question how our roles are changing and how we collaborate in cross-functional teams. Today, it's easy to generate dozens of documents that add volume but not clarity. Keeping a clear view of what's really happening becomes essential.

I joined a newly formed platform team as a Product Coach, combining coaching and hands-on product management. It was the third team I had joined to help build a product mindset, and I was starting to recognize common patterns.

The team was formed by merging three groups with different skills. Everyone understood their responsibilities and brought valuable knowledge, but connecting their work and redefining what created value was challenging. Our goal was to connect those responsibilities to our objectives, measure the impact of what we were building, and plan the next two quarters of 2026 while tracking what we planned against what we delivered.

In my previous product team, Claude had helped me consolidate and cross-check quantitative and qualitative data, allowing us to build Opportunity Solution Trees in two to three days. By combining AI with product judgment and experience, we could refine hypotheses and make decisions faster.

My biggest fear when joining this new team was becoming the bottleneck. Between meeting transcripts, rapid PRD iterations, and continuous feedback, the volume of information was becoming a pain point. That's why I proposed building a centralized repository: a Second Brain that would give AI the team's real context and give everyone a complete view.

#### **The challenge of the initial setup**

What was new to me was the local setup. Installing Homebrew, configuring VS Code, and working directly from the terminal felt overwhelming. Getting past that first hurdle took an afternoon with a software engineer from my consultancy who was also exploring this idea and guided me through the installation.

Within the team, our Engineering Team Lead (ETL) made the project technically viable by creating the initial repository. Together, we combined my product vision with her technical perspective on repository structure and the instructions Claude needed. We decided to use the Opportunity Solution Tree to connect goals with bets and understand whether our work was moving us toward our objectives or whether it was time to pivot.

Once everything was installed, Claude became my operational ally. I could compare data, set baselines, challenge my KRs, document sources, and track progress much faster.

I work in VS Code with the Claude Code extension and an enterprise Claude license. VS Code gives me a visual overview of the repository, while Claude proposes changes I can review and accept. I can request commits, pushes, or pulls in plain language without memorizing Git commands.

Other non-technical team members are learning to use the same setup, while some simply consult the repository.

**For this Second Brain to work, everything starts from:**

- Business ambition and OKRs
- Bets, hypotheses, and initiatives

With that foundation, I use Claude as a thinking partner, asking it to challenge my plans, identify blind spots, and apply product frameworks to the information we already have.

#### **The architecture behind the Second Brain: A repository with real context**

What makes this system powerful is the architecture behind it. Decisions, strategic bets, research, hypotheses, and initiatives live in a versioned repository where each folder answers a specific question.

We discovered that connecting AI to a structured, unified repository is very different from connecting it to a few disconnected Drive documents. With the information organized, Claude can understand dependencies, our customers, our strategic bets, and how we make decisions.

The repository also captures the team's capabilities and capacity distribution, supported by a Run, Build, and Discovery dashboard that shows what we're working on.

#### **The heart of the system: Automatic context**

The key piece of our setup is the AGENT_CONTEXT.md file. Claude reads it automatically at the beginning of each session, eliminating the need to write a long prompt every time.

**For a product manager unfamiliar with repositories, this file essentially acts as the AI's operations manual. It:**

- **Defines its role:** Claude is a thinking partner that challenges assumptions and identifies gaps.
- **Sets product quality standards: **Opportunities must be framed around user problems rather than disguised solutions, and every initiative needs a hypothesis backed by evidence.
- **Keeps the system organized:** Clear rules define where research, insights, and decisions belong.

Claude works within the structure and practices of our product team.

**Repository structure**

![image](https://www.thoughtworks.com/content/dam/thoughtworks/images/photography/inline-image/insights/blog/bg_inline_platform_product_repository_structure.png)

Each folder serves a specific purpose, from our ways of working and OKR framework to opportunities, hypotheses, research insights, and team responsibilities.

#### **From meeting to actionable decision**

**We turned our daily workflow into concrete steps to keep information organized and protect the backlog:**

- **Intake: **Meeting summaries or raw notes go into intake/inbox/.
- **Strategic check:** Claude compares discussions against strategy/bets.md to assess whether ideas support our priorities.
- **Documentation: **Decisions become ADRs (Architectural/Product Decision Records), while new opportunities are drafted in discovery/opportunities/.
- **Clean execution: **Only refined tasks and epics reach Jira, never raw brainstorming.

We also use custom Skills built by people on the team. Commands like /shape or /research follow discovery sequences we've validated internally to produce PRDs and research syntheses that meet our standards.

**How the tools connect**

![image](https://www.thoughtworks.com/content/dam/thoughtworks/images/photography/inline-image/insights/blog/bg_inline_ai_integration_workflow.png)

#### **The impact on our day-to-day work**

Keeping context accessible means we spend less time digging through old Slack, Google Chat, or Drive threads and more time working with the information we have.

**In practice, we've seen several changes:**

- **Refinements with purpose: **Sessions focus on solving concrete problems and pain points.
- **Faster course correction:** When metrics aren't moving, we adjust direction based on centralized evidence.
- **Strategy connected to execution**: It's easier to compare what we planned against what's happening in development.
- **Faster collaboration: **We can prototype ideas and visualize information through HTML dashboards to discuss concrete proposals with design and engineering.

One example is the web app we built, organized into three tabs: Discovery, Portfolio, and Strategy. It brings together Continuous Discovery data, OKRs, system signals, insights, and goal tracking, while showing which portfolio activities are in Run, Build, and Discovery.

We can also cross-reference interviews with form feedback to measure the impact of new features and operational changes.

The difference is particularly visible in our status reports. Previously, we had no metrics to report or a way to connect each capability to its milestones and learnings. Reports were activity summaries that took about a week to prepare.

Today, every capability is connected to its milestones, metrics, and learnings. We can report what moved forward, what moved the numbers, and what we learned. Reports are ready in one or two hours and tailored to different audiences, from technical leads and the UX lead to squads and VPs.

#### **My takeaways**

This Second Brain isn't finished. It's a system that evolves as we keep learning.

At first, I thought the biggest impact would come from automating Jira ticket creation. Instead, the real shift happened when everyone understood where we were heading and what we wanted to achieve. With that clarity, the team became more autonomous in creating its own tickets.

Another lesson is that sharing too much information at once can be overwhelming. The repository allows me to store insights and share them at the right moment, so we can analyze them together with the full context.

Day to day, this gives me more capacity to analyze data, debate priorities, challenge my own insights, and present information in a more organized way. Because everything lives in a repository, we can continue exploring different ways to visualize information and compare sources.

Ultimately, this allows me to focus on where I add the most value in my role: opening a clear path toward what really matters and walking it together with the team. It makes our product development lifecycle (PDLC) more agile and actionable as we continue discovering better ways to build together.

Disclaimer: The statements and opinions expressed in this article are those of the author(s) and do not necessarily reflect the positions of Thoughtworks.
