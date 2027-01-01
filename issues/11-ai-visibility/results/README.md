# The test

Run by the author on 1 January 2027. Everything below is what was measured; nothing is estimated.

## 1. The author's own site, before and after

The site had the usual "AI optimisation" in place already: every AI crawler allowed in robots.txt, an llms.txt, a sitemap and structured data. An outside audit still found six gaps.

| Gap found | Before | After |
|---|---|---|
| The benchmark page, the site's main tool, without JavaScript | 73 words, the text "Loading...", no H1, no page-specific structured data | 583 words: heading, method, the six dimensions with their averages, five questions and answers, WebApplication and FAQPage data |
| The research report page | 242 words; the findings only in the PDF | 723 words: key findings, the three boundary conditions, what to do Monday, method, how to cite, Report structured data |
| Dates | No page showed a date; no dateModified anywhere | A visible "Last updated" line and dateModified on every tool, guide and report page |
| Sitemap dates | All 21 entries with the same date and time to the second: the deploy time | Each page's real content date |
| Share previews | One image for every page; the guides had none | One generated image per page, with its own headline |
| Contact route for agents | A contact link on the page, none in the structured data | contactPoint in the Organization data |

After the fixes, the checker scored the home page 95 and the benchmark page 97 out of 100.

**What this does not show yet:** whether AI assistants cite the site more often. The panel below is the baseline for that.

## 2. The checker on public sites of different kinds

To see whether the checks separate real differences, the checker ran on eight public pages of different kinds. They are not named; the point is the pattern.

| Kind of page | Score | What held it back |
|---|---|---|
| A payments company's home page | 92 | No date on the page |
| A global industrial corporation's home page | 87 | No date; no contact route an agent can find |
| A second global industrial corporation | 83 | Structured data only as microdata; no organisation described |
| An encyclopedia article | 79 | No meta description, no sitemap |
| A large news publisher's section page | 76 | robots.txt blocks ChatGPT search, Claude search and Perplexity |
| An EU legal database page | 62 | No description, no structured data, no share preview, no main heading |
| A second large news publisher | no score | A bot check instead of the page, and robots.txt blocks all AI search crawlers |
| A third industrial company | no score | A bot check instead of the page |

Two of eight pages refused the checker outright. For a company that wants to be found in AI answers, that is the most important finding there is, and it is usually a setting at the CDN rather than a decision anyone made.

**A limit of the checker:** it is one automated visitor from one server in the EU. A site may treat it differently from the large AI crawlers, which are verified by their published IP addresses. A refusal is a strong hint to check the bot protection, not proof that every crawler is refused.

## 3. The panel baseline

The 20 questions, adapted to the author's site, were set up in a sheet on 1 January 2027. The first scores follow here once the baseline has been run in ChatGPT, Claude, Perplexity and Gemini, and then monthly.

| Month | Panel total (of 240) | Note |
|---|---|---|
| January 2027 | to be run | baseline, the day after the fixes went live |

## What changed in the kit after the test

- The author and date checks first failed corporate home pages for having no author. An author matters on articles, not on a home page, so the check now asks for one only on article pages.
- Links to sister subdomains (for example a language edition) first counted as external, so a portal page with many language links scored zero. They now count as the same site.
- A sitemap where every page shares one date, without a time, is no longer flagged: a young site may really have changed everything on one day. Identical dates *and* times still are.
