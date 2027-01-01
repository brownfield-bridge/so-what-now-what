# The product-page test for agents

An agent working for a buyer (a procurement assistant, a specifier's AI, a buyer asking ChatGPT to compare three suppliers) tries to answer a few concrete questions from your pages. Pick your three most important product pages and check each question without logging in and without clicking anything that needs JavaScript. Use the browser's "view source", or ask an AI with web access to answer them from the page alone.

| # | Can an agent find, in the page text... | In place? | Where it is now |
|---|---|---|---|
| 1 | What the product is, in one sentence, near the top | | |
| 2 | The key specifications as text or a table, not only in a PDF or an image | | |
| 3 | The standards, approvals and certificates it meets | | |
| 4 | Sizes, variants or models, with their identifiers | | |
| 5 | Where to download the datasheet, manual and declarations, as plain links | | |
| 6 | Which markets or countries it is sold in, and through whom | | |
| 7 | How to ask for a quote or find a distributor, as a plain link | | |
| 8 | Who makes it: company name, address, a contact | | |
| 9 | When the page was last updated | | |
| 10 | Product structured data (schema.org Product) with name, identifiers and manufacturer | | |

Seven or more: an agent can work with the page. Four to six: it will answer with gaps, and may fill them from a distributor's or competitor's page instead. Three or fewer: the agent will most likely answer from someone else's page.

**The example.** A fictional maker of industrial floor-cleaning machines checked its best-seller page. The specification table was an image, the approvals were listed only in the PDF, and the "Request a quote" button opened a form through a script. Score: 3. Moving the specification table and approvals into page text, and adding a plain link to the quote form, took the marketing team one afternoon per product family.
