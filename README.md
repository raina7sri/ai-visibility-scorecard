# AI Visibility Scorecard

A free, browser-based tool for checking whether AI assistants recommend a business when buyers ask questions, and whether what they say about it is right.

I built it with Claude Code as part of [Aurics.ai](https://aurics.ai) and use it on my own and client sites. It is open source so the method is visible and reusable.

**Try it:** [live tool](https://raina7sri.github.io/ai-visibility-scorecard/) · **About it:** [Aurics.ai page](https://aurics.ai/labs/ai-visibility-scorecard) · **Write-ups:** [building the tracker](https://gtmbuilder.substack.com/p/one-ai-assistant-gap-is-still-a-gtm), [four AEO tools](https://gtmbuilder.substack.com/p/experience-why-i-built-four-aeo-tools), [the six-layer AEO + SEO checklist](https://gtmbuilder.substack.com/p/framework-an-aeo-seo-build-checklist)

---

## What it does

You pick about 10 questions your buyers actually ask. You ask each one in six AI surfaces: ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews and Google AI Mode. You record what each answer says about the business, and the dashboard turns those records into the measures below, reported for each surface separately.

## What it measures

| Measure | The question it answers |
|---|---|
| **Recommendation rate** | Does the answer recommend the business, not just list it? |
| **Mention rate** | Is the business named at all? |
| **Share of voice** | How often is it named compared with competitors? |
| **Citation rate** | When it is named, is its website linked as a source? |
| **Positioning right** | Is it described the way it describes itself, or as a narrower version? |
| **Accuracy** | Are the facts right: price, offer, location, hours? |
| **Cited page supports answer** | Does the linked page actually back up what the answer says? |
| **Can act** | Could a buyer act on the answer: right offer, booking link and phone number? |
| **Average position** | Where does it appear in a list of options? |
| **Third-party pages cited** | Which other sites does the answer rely on? This becomes the list of outside pages to correct or get onto. |
| **Ad shown** | Is there a paid placement, the business's or a competitor's? Kept separate from the unpaid answer. |
| **No AI answer** | Google showed no AI answer for that question. Left out of the rates. |

## Why it is scored by hand

The developer versions of these models (their APIs) do not answer the way the consumer apps do: the apps search the web and cite sources live. Automating the consumer apps breaks their terms. So the faithful measurement is to ask the question in the real app and record what a buyer would see. The tool makes that fast and consistent.

## Where it has been used

On an education startup's relaunched website (anonymized), one run of 10 buyer questions across four assistants found the business recommended in 67% of answers, while Gemini linked the site far less often than ChatGPT and Perplexity did. A later check caught ChatGPT recommending the business with the wrong offer, which is why accuracy and "can act" are scored separately from being recommended.

## How to use it

1. Open the [live tool](https://raina7sri.github.io/ai-visibility-scorecard/), or download this repository and open `index.html` in a browser. Nothing to install; your scores stay in your browser.
2. Under **Configure**, enter your business, competitors, questions and AI surfaces.
3. Ask each question in each surface, in a fresh chat, and record the answer in its row.
4. Save the first pass as **Baseline**. Re-score in **Current** each month to see what changed. **Export CSV** to keep a record.

Mix quick lookups ("best X near me") with research questions ("which X works for my situation"). Answers vary from run to run, so repeat your few most important questions three times.

Two kinds of data appear on the page. The case study figures under "Field-Tested in Production" come from a real run on the education startup's site, anonymized as ABC. The scoring table that loads first is filled with sample data (an illustrative brand and competitors) so the dashboard works before you add your own; it will be replaced with the real December run, anonymized.

## Files

- `index.html`: the tool and page
- `data.js`: the demo data and default settings (edit it to change the defaults)
- Icons, logo and social image
- `LICENSE`: MIT

## Changelog

- **2026-12-11:** README rewritten for readers who are not developers. Case study now described as an education startup.

- **2026-12-10:** Two new per-answer fields and dashboard cards: **Cited page supports answer** (Yes, Partial, No) and **Can act** (right offer, link and phone). Both are in the CSV export. Run guidance now says to mix quick lookups with research questions and to re-run the highest-stakes questions three times, since single runs vary.

- **2026-12-08:** Google AI Overviews and AI Mode added as default surfaces, with a "No AI answer" mark that is excluded from rates. New per-answer fields: positioning (described in full, partially, or wrongly), third-party pages cited (your off-site list), and ad shown (yours, a competitor's, or none), tracked apart from organic presence. Per-surface table shows "not scored yet" instead of 0%. CSV export restored (the button had no function behind it). Case study corrected to 10 questions × 4 assistants.
