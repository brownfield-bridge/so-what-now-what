# The fix list, ranked by value per hour

Ordered from the fixes that unblock everything else to the ones that polish. "Owner" is who usually does it; in a small company one person may be all three.

## 1. Let AI in (do these first; nothing else counts until they are right)

| Fix | Why it matters | Owner | Typical effort |
|---|---|---|---|
| Stop refusing automated visitors: review bot protection at the CDN or firewall (Cloudflare, Akamai and others have AI-crawler settings of their own) | A page that answers 403 or a bot check is invisible to every AI crawler, whatever robots.txt says | Web team | 1 hour |
| Allow the search and user-triggered crawlers in robots.txt: OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Googlebot, Bingbot | Blocking them keeps you out of AI search answers. Note: OpenAI and Perplexity say their user-triggered fetchers may not follow robots.txt, so a block there is a request, not a wall | Web team | 30 minutes |
| Remove `noindex` from pages you want found | A noindex page is dropped from search indexes, AI ones included | Web team | 15 minutes |
| Decide on training crawlers (GPTBot, ClaudeBot, Google-Extended and others) on purpose | A business choice, not a fix: blocking them does not remove you from AI search | Marketing + leadership | One decision |

## 2. Make the text readable

| Fix | Why it matters | Owner | Typical effort |
|---|---|---|---|
| Render the main content on the server, or pre-render it | Many AI crawlers do not run JavaScript. An app shell that shows "Loading..." is an empty page to them | Web team | Days, once, per template |
| Put the key facts of every datasheet, certificate and brochure on an HTML page as well | PDFs are found less often and quoted less accurately, and they hold no links | Marketing, then web team for the template | 30 minutes per product |
| One H1 per page; H2 sections phrased as the questions buyers ask | AI engines lift answers section by section | Marketing | 15 minutes per page |
| A 40 to 60 word answer directly under the H1 | The top of a page is what gets quoted | Marketing | 15 minutes per page |
| A title of 30 to 60 characters, topic first, brand last; a description of 120 to 160 characters with one concrete fact | The first thing a crawler and a human read | Marketing | 10 minutes per page |

## 3. Make it trustworthy and quotable

| Fix | Why it matters | Owner | Typical effort |
|---|---|---|---|
| JSON-LD: Organization on every page; Product, Article, FAQPage or HowTo where they fit | Tells machines what the page is, without guessing | Web team, with marketing for the content | Half a day per template |
| A visible "Last updated" date and dateModified; change it only when the content changes | Freshness is a trust signal, and dates that move on every deploy are ignored | Marketing + web team | 1 hour per template |
| Name the author or owner on articles and guides; describe the company in Organization data (name, logo, address, official profiles) | Answers the question "who says so?" | Marketing + web team | 1 hour |
| A canonical link on every page | Copies and tracking links count as one page | Web team | 30 minutes |
| og:title and a 1200 × 630 og:image per page | Links shared in chat tools and on LinkedIn show a clear preview | Marketing + web team | 1 hour per template |

## 4. Give agents a path

| Fix | Why it matters | Owner | Typical effort |
|---|---|---|---|
| A sitemap listed in robots.txt, with the real content date per page | Crawlers find new and changed pages faster | Web team | 1 hour |
| Menus and product lists as plain `<a href>` links, not only buttons and scripts | Agents and crawlers move through links | Web team | Varies |
| A contact or quote link on every page, and contactPoint (phone, email, area served, languages) in Organization data | The step an agent needs to act for a buyer | Marketing + web team | 1 hour |
| Optional: an llms.txt listing your key pages | Low cost; an emerging convention that the large AI search engines have not said they use | Marketing | 30 minutes |
