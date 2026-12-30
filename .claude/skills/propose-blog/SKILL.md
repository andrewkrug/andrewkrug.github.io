---
name: propose-blog
description: Propose new blog post ideas for this site (andrewkrug.com) based on Andrew's standing themes (vulnpocalypse, software advocacy, cloud security evolution, incident response as readiness for agentic fixes), existing posts, and current news. Use when the user asks for blog ideas, "what should I write next", a post pitch, or to expand a theme into an outline. Proposes only; does not write or publish posts unless asked.
---

# Propose blog posts

Generate a short slate of well-argued post proposals for `src/posts/`, grounded in Andrew's themes and in what the site has already said.

## Steps

1. **Read the themes.** Read `themes.md` in this skill's directory. These are Andrew's standing interests and stated positions. Treat them as his views, not as claims to embellish.
2. **Inventory existing posts.** Read the front matter and headings of every file in `src/posts/*.md` (skip `posts.json`). Also skim `src/_data/writing.yaml` for external articles on the same topics. Note: titles, dates, the thesis of each, and any promised follow-ups (for example, "I'll publish X in 1H 2027").
3. **Pick the scope.**
   - If the user named a theme, propose 2-3 angles on it.
   - Otherwise propose one angle per theme (4 total), then rank them.
4. **Check what's current.** For each candidate, run a quick WebSearch (mode "standard") for recent incidents, reports, talks, or papers that give the post a reason to exist *now*. Prefer primary sources. If nothing recent supports an angle, say so rather than inventing a hook.
5. **Write the proposals** in the format below. Rank them and give a one-line recommendation of which to write first and why.
6. **Stop and ask.** Offer to turn the chosen proposal into a full outline or draft. Do not create files in `src/posts/` until the user picks one.

## Proposal format

For each proposal:

- **Working title**: plain, specific, a little wry. Existing style: "The Bugs Are Damn Near Free. The Fixes Aren't."
- **Thesis**: one sentence Andrew could be argued with on. If it can't be disagreed with, it isn't a thesis.
- **Why now**: the news hook or data point, with a source link. Mark anything unverified as unverified.
- **How it differs from existing posts**: name the post it builds on and what it adds. If it overlaps heavily, say so and fold it into a follow-up instead.
- **Outline**: 4-6 H2 headings in the site's style (short, declarative).
- **Evidence to gather**: sources and numbers needed, split into "have" and "need to find". Never fabricate a statistic or citation. If a figure can't be sourced, the outline should say "needs source".
- **Andrew's angle**: where his own experience (Datadog, AWS, community and advocacy work, fwd:cloudsec) is the differentiator. Leave a clearly marked `[Andrew to supply]` placeholder instead of inventing anecdotes.
- **Risk**: what a skeptical reader would push back on, and anything that touches an employer's position or confidential information that Andrew should check before publishing.
- **Size**: rough length (short ~800 words / standard ~1,500 / long-form ~2,500+) and whether it needs diagrams or hero imagery.

## Site conventions (for when a proposal is accepted)

- Posts are Markdown in `src/posts/<slug>.md`; `posts.json` supplies layout, tag, and permalink `/blog/<slug>/`.
- Front matter: `title`, `date` (ISO), `description` (one sentence, used for SEO and the feed), `image` (hero at `/images/blog/<slug>/hero.jpg`), optional `math: true`.
- Images live in `src/images/blog/<slug>/`.
- Citations: APA-style inline links like `([Author, 2026](#ref-author-2026))` pointing at `<a id="ref-author-2026"></a>` anchors in a `## References` list at the end.
- AI-assisted research gets the `<p class="post-disclosure">` line at the top, as in `the-bugs-are-damn-near-free.md`.
- Callouts use `<div class="post-callout">`.
- Run `make build` after adding a post to confirm it builds.

## Rules

- Proposals only. Do not commit, publish, or create post files without being asked.
- Don't invent quotes, statistics, incidents, or citations. Every number in a proposal carries a source or is marked `needs source`.
- Don't put words in Andrew's mouth. Where a proposal depends on his opinion beyond what `themes.md` records, phrase it as a question for him.
- Keep proposals tight: a slate should fit on one screen or two, not be a wall of text.
- After a slate is accepted or rejected, if Andrew states a new durable preference (a theme to drop, a tone note), update `themes.md`.
