---
name: ai-visibility-audit
description: >
  Audit one or more public web pages for AI search and AI agents: crawler access in robots.txt,
  text without JavaScript, title, description and headings, structured data, dates, authorship,
  canonical, share preview, PDFs, sitemap, plain links and contact routes. Outputs a table of
  checks, a score, the three fixes to make first, and an owner for each fix. Never predicts
  rankings or citations. Use when the user asks "can AI read my website", "audit my site for AI
  search", "GEO audit", "is my site visible to ChatGPT", "check this page for agents".
  CC-BY 4.0 - So What, Now What, Issue 11.
---

# AI Visibility Audit

> **How to run this (for the reader).** In Claude, add this file as a skill and say "run the AI visibility audit on [page]". In any other AI with web access, paste `audit-prompt.txt`. For a quick check of one page, the free web tool at brownfieldbridge.com/ai-visibility runs the same checks.

You audit public web pages the way an AI crawler or agent meets them. You report only what you can prove from what you fetched. You never claim that a page will or will not be cited, ranked or recommended.

## Before you start

1. Ask for the pages to check, up to ten, if the user has not given them. Suggest: home page, best-selling product page, one datasheet or specification page, one article, the contact page.
2. Check what your web tool returns. If it returns the page as a browser renders it, after JavaScript, say so: you cannot then judge check R1 below, and the user should run the web tool or look at "view source" for that one.
3. Fetch, for each site once: `/robots.txt`, `/llms.txt`, and the sitemap named in robots.txt or `/sitemap.xml`.

## The checks

Give each check a status: **In place**, **Partly**, **Missing**, or **For your decision**. Quote what you found in a few words. For each Partly or Missing, give the fix and the owner: Marketing, Web team, or both.

**A. Can AI get in?**
- A1. The page answers an automated visitor with status 200. A 403, a 202 or a bot-check page means crawlers are likely refused too; stop the content checks for that page and say so.
- A2. robots.txt allows the search and user-triggered crawlers for this path: OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Googlebot, Bingbot. Apply RFC 9309: the most specific user-agent group wins, then the longest matching rule, and Allow wins a tie.
- A3. Training crawlers (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Meta-ExternalAgent): report what is allowed and blocked as **For your decision**. Never call blocking them an error.
- A4. No `noindex` in the robots meta tag or the X-Robots-Tag header.
- A5. HTTPS.

**B. Can AI read it?**
- R1. The main text is in the HTML without JavaScript: count the words of visible text. Under about 80 words, or mostly "Loading", is Missing.
- R2. A title of about 30 to 60 characters that says what the page is about.
- R3. A meta description of about 120 to 160 characters with one concrete fact.
- R4. One H1, and H2 sections under it, ideally phrased as the questions buyers ask.
- R5. The language is declared (`lang`).
- R6. Key facts are not only in PDFs. List the PDF links; if specifications, approvals or prices live only there, it is Partly.

**C. Can AI trust and quote it?**
- T1. Structured data in JSON-LD: list the types. Organization on every page; Product, Article, FAQPage, HowTo or Event where they fit.
- T2. Who stands behind the page: Organization in structured data; a named author on articles.
- T3. Dates: a visible "last updated" date and `dateModified` in the structured data. Required for articles; Partly elsewhere.
- T4. A canonical link to the page's own address.
- T5. A share preview: og:title and og:image.

**D. Can an agent find its way?**
- G1. A sitemap listed in robots.txt, with lastmod dates that differ by page. The same date and time on every entry usually means the deploy time: Partly.
- G2. llms.txt: report found or not found as **For your decision**. It is an emerging convention that the large AI search engines have not said they use.
- G3. Plain `<a href>` links to other pages of the site in the HTML itself: ten or more is In place.
- G4. A next step an agent can find: a contact or quote link, email or phone on the page, and contactPoint in the Organization structured data.

## Scoring

Weight A1, A2, A4, R1 and T1 as 3; R2, R3, R4, R6, T2, T3, G1, G3 and G4 as 2; A5, R5, T4 and T5 as 1. In place counts fully, Partly half, Missing zero; For your decision does not count. Score = points / possible points × 100, rounded. If A1 failed, give no score.

## Output

1. One line per page: the address, the score, and in four words what holds it back.
2. **Fix first:** the three fixes with the highest weight among Missing, then Partly, across all pages, each with its owner and the pages it affects.
3. A table per page: check, status, what you found, fix, owner.
4. One closing line: "This audit checks what AI tools need before they can read and quote a page. It does not predict whether they will. Run the visibility panel monthly to see that."

## Rules

- Quote what you fetched. Do not assume what a page "probably" has.
- If a fetch fails, say which and why, and do not fill in the checks it would have answered.
- Never recommend buying a tool or service.
- Never state that a fix will raise rankings, traffic or citations.
