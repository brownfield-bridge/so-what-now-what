# Can AI find, read and quote your company?

*Companion kit for* ***So What, Now What*** *- Issue 11: "Your buyers ask AI first. Can it read your website?"*

Buyers now ask ChatGPT, Claude, Perplexity and Gemini for suppliers, specifications and alternatives before they ever visit a website. Whether your company shows up in those answers starts with something much less mysterious than "AI optimisation": can an AI crawler get into your pages, read the text without running JavaScript, tell who stands behind it and when it was written, and find the next step? This kit checks exactly that, page by page, and turns every gap into a fix with an owner.

It does not promise rankings or citations. Nobody can. It checks what is provable, and it gives you a monthly panel to see whether anything changes.

License: CC-BY 4.0. Use it, adapt it, ship it inside your own work. A credit back to *So What, Now What* is appreciated, not required.

## What's here

- **[The AI Visibility Check](https://brownfieldbridge.com/ai-visibility)** - start here. The free web tool: enter one page, get about twenty checks in four groups, a score, and the three fixes to make first. Stores nothing.
- **[`visibility-audit.skill.md`](visibility-audit.skill.md)** - the same audit as a skill for Claude, for when you want to run it inside your own AI account, on many pages, or on pages the web tool cannot reach.
- **[`audit-prompt.txt`](audit-prompt.txt)** - the same audit as a plain prompt for any AI with web access.
- **[`fix-list.md`](fix-list.md)** - the fixes ranked by value per hour, split into what marketing can do alone and what needs the web team or agency.
- **[`agent-readiness.md`](agent-readiness.md)** - the product-page test: can an agent find a product's specification, approvals, documents and a way to ask for a quote, without a human clicking through?
- **[`visibility-panel.md`](visibility-panel.md)** and **[`panel-template.csv`](panel-template.csv)** - 20 buyer-question patterns to ask four AI assistants once a month, a 0 to 3 scoring rule, and a sheet to log it.
- **[`results/README.md`](results/README.md)** - the test: the author's own site before and after the fixes, the checker run on public sites of different kinds, and the baseline panel.
- **[`SOURCES.md`](SOURCES.md)** - the crawler documentation and research the checks rest on.

## How to run it

**1. Check five pages (20 minutes).** Your home page, your best-selling product page, one datasheet or specification page, one article or case study, and the contact page. Use the web tool or the skill. Write down the score and the "Fix first" list for each.

**2. Read the access results first.** If the check could not see a page, or robots.txt blocks the search crawlers, nothing else matters yet. That is usually one conversation with the web team or agency, often about a bot-protection setting at the CDN.

**3. Sort the fixes by owner.** Use `fix-list.md`. Marketing can write titles, descriptions, headings phrased as buyer questions, visible dates and the key facts of each PDF as page text. The web team does rendering, structured data, the sitemap and crawler access.

**4. Run the panel once before you fix anything.** Ask the 20 questions in `visibility-panel.md`, adapted to your market, in four assistants. Score them. This is your baseline.

**5. Fix, then re-check the same five pages.** The checks should move within a day of a fix going live.

**6. Re-run the panel monthly, for at least three months.** AI answers change slowly and vary by chance. Judge the trend, not one month.

## What moved when the author ran it

On the author's own site, the benchmark page scored as empty to a crawler: 73 words and "Loading...", no heading, no structured data. After server-rendering its introduction, method and questions, the same page scored 97 out of 100. The full before-and-after, and the panel baseline, are in `results/README.md`. Whether AI assistants cite the site more often is not known yet; the panel will show it.

## Two things this kit will not tell you to do

- **Block or allow training crawlers.** GPTBot, ClaudeBot and Google-Extended collect text to train models. Blocking them is a legitimate business choice, and it does not keep you out of AI search answers. The kit shows what you allow and leaves the choice with you.
- **Write for machines instead of people.** Every fix here also helps a human reader: clear titles, the answer near the top, dates, a named owner, facts in text instead of only in a PDF.

---

*The checks follow the crawler documentation published by OpenAI, Anthropic, Perplexity and Google, RFC 9309 for robots.txt, and schema.org. See `SOURCES.md`.*
