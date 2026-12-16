---
title: "Folio: read and review folders of Markdown"
notion_id: 43854f1c-7d23-8187-bbfd-ee560e167fa0
notion_url: https://app.notion.com/p/Folio-read-and-review-folders-of-Markdown-43854f1c7d238187bbfdee560e167fa0
last_edited: 2026-12-16T00:57:00.000Z
source_url: https://crazzybot.github.io/folio/
tags: ["English", "Documentation", "Markdown", "Productivity", "Software Development", "Collaboration", "Tool", "unknown"]
---
## For the documents you have to read closely

Writing Markdown got cheap: coding agents draft a spec or a proposal
          in minutes. Reading it carefully didn't. Folio is built for that part.

Specs and design proposals
            Open a project's docs folder and read the whole set with an outline, diagrams and code, then mark what needs another pass.


            Architecture decision records
            See which decisions are accepted, proposed or superseded, and find the one you half remember with search across titles, headings and full text.


            Research and AI-written reports
            Highlight claims, note your doubts beside them, and find every note again in one list.


            A project you're new to
            Learn how a project works from its docs: which decisions still hold, how they link up, and where the term you just met is defined.

## For the people who decide what gets built

And for the people who build it, and need to know what was decided.

Architects
            Answer the open decisions in a proposal, accept or reject ADRs, and see at a glance which decisions still hold.


            Product creators
            Approve the spec before anything is built, and steer a prototype from it.


            Developers
            Read what was decided and why before you change the code, with search, an outline and links between documents.

## Every file, in its place

Point Folio at a folder and it lists every Markdown file inside,
            including sub-folders, grouped the way you filed them. Edits you make
            in any other app show up straight away.

- **Folders stay tidy.** Chains like api / v2 merge into one row, and numbered files such as `0015-hmac.md` show their number before the title.
- **An outline beside each page** marks the section you're reading and jumps to any heading.
- **Links between notes work.** Click through, and Back returns you to where you were.
- **Focus on one folder** when a repo holds more than you're reviewing: the list and search narrow to it.

![image](https://crazzybot.github.io/folio/img/app-light.webp)

## Know where each decision stands

Folio reads a document's status, date, decision makers and tags
            from its front matter, or from the `Status:` line ADR
            templates write, and shows them in the list and above the page.

- **Status at a glance.** Accepted, proposed and superseded documents each get their own icon, and retired ones are dimmed.
- **Filter by status and tag** to see only what's still proposed, or every decision about retries.
- **Follow the history.** "Superseded by ADR-0005" links to the decision that replaced it.
- **Give your verdict.** A note on the whole document can ask for it to be accepted or rejected, and leads its review notes, so the agent that wrote it makes the change.

![image](https://crazzybot.github.io/folio/img/status.webp)

## Find the line you half remember

Search titles and headings as you type, and a matching heading opens
            the document at that section. Switch to full-text search to see every
            matching line under its document, highlighted where it appears.

- **Full-text search** with ⇧⌘F or Ctrl+Shift+F
- **Find in the open page** with ⌘F or Ctrl+F, with a running match count

![image](https://crazzybot.github.io/folio/img/search.webp)

## Set the page the way you like to read

Choose a light or dark theme, or follow your system. The Book style
            sets text in a serif with room to breathe; Compact fits more on screen.
            Reading width and font size are one click away, and your choices apply
            when you print or save a PDF too.

- **Your own CSS** on top of any style, reloaded as you save it
- **Fits a narrow window.** The document list and outline slide in as drawers, so the live demo reads well on a phone.

![image](https://crazzybot.github.io/folio/img/book.webp)

## Mark it up as you read

Highlight a passage in one of four colours, write a note beside it,
            or bookmark the section you'll come back to. Marks live in Folio's
            own folder, never in your documents, and follow the text when a
            file is edited, moved or renamed.

- **Every mark in one place.** The Marks view lists the highlights, notes and bookmarks of the whole workspace, with a filter.
- **Not for the agent.** Lock a note to keep it out of the review: it's never sent to an agent.
- **Highlight** with ⇧⌘H, **bookmark** with ⌘D, **copy notes** with ⇧⌘C

![image](https://crazzybot.github.io/folio/img/marks.webp)

## Review with your coding agent

Folio is the other end of your coding agent's loop. The agent
            writes and revises the documents; you read them in Folio, mark
            them up and send your notes back. Its replies come back on each
            note, beside the passage.

- **Send, don't paste.** With the agent waiting for your review, **Send** hands it your notes. Or copy them as Markdown with file paths and lines, for any agent.
- **Its questions, on the passage.** The agent asks where the question belongs. Answer in words, or pick one of its options with a click.
- **Claude Code beside your documents.** The agent panel runs Claude Code in your folder, with your own login, so a round needs no other app.
- **Know when it replied.** A notification and a badge on the app's icon tell you, even while you're in another app.

![image](https://crazzybot.github.io/folio/img/app-dark.webp)

## Build first, with the specs written as you go

Ask Claude Code for a change, in Folio's agent panel, with Folio's
          plugin. It builds it and writes the specs and ADRs at the same time,
          so the next session knows each decision and why it was made.

1. Build
            `/folio:build` builds the change and records each decision in the spec or an ADR: the rule, why, and what it was chosen over.


            2. Review
            Try the result and read the documents. The agent asks only what blocks it, and puts the choices it built on their passages for you to change with a click.


            3. Change it with a note
            What you'd change goes on the spec as a note. The next round changes the code and the spec together.


            4. Or agree first
            When a wrong start would be expensive, `/folio:draft` writes the specs for you to accept, then `/folio:plan` and `/folio:implement` build them.

Folio shows the decisions, not the diffs: code review stays in your
          editor or the pull request.
          [How it works](https://crazzybot.github.io/folio/docs/guide/build-first)

## Renders what you actually write

Folio reads the Markdown found in real notes and docs, not just the
          basics. Nothing to install or switch on.

GitHub-flavoured Markdown
            Tables, task lists, strikethrough and autolinks.


            Mermaid diagrams
            Drawn to match your theme. Open any diagram in the full window to zoom and pan.


            Math
            Inline `$…$` and display `$$…$$` formulas, typeset with KaTeX.


            Code
            Syntax highlighting for common languages, and a copy button on every block.


            Images and attachments
            Images from your folder or the web. Linked PDFs, spreadsheets and other files open in their own apps.

## Made for the keyboard

| ↑ ↓ ← → Enter | Move through the document list, open and close folders |
| --- | --- |
| ⌘B / Ctrl+B | Show or hide the sidebar |
| ⌘F / Ctrl+F | Find in the open document |
| ⇧⌘F / Ctrl+Shift+F | Search the text of every document |
| ⇧⌘H / Ctrl+Shift+H | Highlight the selection in the last colour |
| ⌘D / Ctrl+D | Bookmark the open document |
| ⇧⌘C / Ctrl+Shift+C | Copy the open document's review notes |
| ⌘, / Ctrl+, | Open settings |
