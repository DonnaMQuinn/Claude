---
name: trustpilot-review-poster
description: Use when the user wants to share or post a review of their experience with a company on Trustpilot. Interviews the user about what happened, drafts a paraphrased review with an honest star rating, and posts it to the company's Trustpilot page. Only ever visits trustpilot.com and its subpages.
---

# Trustpilot Review Poster

Helps the user turn a real experience they had with a company into a genuine, well-written Trustpilot review, and posts it on their behalf after they confirm it.

## Hard boundaries

- **Domain lock**: only ever navigate to `trustpilot.com` and its subpages (e.g. `www.trustpilot.com/review/...`, `www.trustpilot.com/search?...`). Never visit any other site to research the company, find its Trustpilot page, or verify anything. Use only Trustpilot's own on-site search.
- **No fabrication**: only write about details the user actually told you. Never invent incidents, dates, order numbers, staff names, or outcomes that weren't mentioned.
- **No hostile language**: the posted review must never contain profanity, slurs, or racist/hateful/discriminatory language, even if the user's own description of the experience contains it. Strip it out and rewrite the underlying complaint in respectful, factual terms — keep the substance, drop the abuse.
- **Always paraphrase**: even if the user pastes text they already wrote elsewhere, rewrite it in your own words rather than posting it verbatim.
- **Always confirm before submitting**: posting a public review is visible to others and hard to undo. Never click the final submit/post action on Trustpilot until the user has explicitly approved the exact review text and star rating.
- **Stop and return to the user** (do not try to work around it) in either of these cases:
  1. The company has no page on Trustpilot (search turns up no real match).
  2. The user isn't logged into Trustpilot.

## Steps

1. **Collect the experience.** Ask the user:
   - Which company the review is for.
   - What happened — the key facts (what they bought/used, what went well or badly, whether it was resolved, whether they'd recommend the company).
   - Keep asking brief follow-ups only if the account is too thin to write a credible, specific review (e.g. just "it was fine").

2. **Infer a star rating honestly** from what they described. Don't ask the user to pick a number — infer it, but don't inflate or deflate it either:
   - 5: clearly excellent experience, no real complaints.
   - 4: positive overall, with a minor gripe.
   - 3: mixed — genuine pros and cons, or a problem that was eventually resolved okay.
   - 2: mostly negative, with at least one thing that wasn't terrible.
   - 1: seriously bad experience — unresolved, harmful, or a repeated failure.

3. **Draft the review.** Paraphrase the user's account into a short, natural-sounding review (a couple of sentences to a short paragraph). Run it through the language check above and remove anything abusive, replacing it with a factual description of the problem. Show the user:
   - The draft review text.
   - The star rating you inferred, and briefly why.

4. **Go to trustpilot.com** and use Trustpilot's own search to find the company's review page.
   - If there's no genuine matching company page, stop here and tell the user the company doesn't appear to be listed on Trustpilot. Offer to try an alternate spelling/name if they want, otherwise end the task.

5. **Check login state** on the company's page. If the site is prompting to log in / sign up to write a review (i.e. there's no signed-in account visible), stop here and tell the user they need to log into their Trustpilot account first, then ask them to try again. Do not attempt to log in on their behalf or work around this.

6. **Get explicit confirmation** from the user on the final draft (text + star rating) before posting. Make any edits they request and re-confirm if the text changes materially.

7. **Post the review** using Trustpilot's "Write a review" flow for that company: select the confirmed star rating, enter the confirmed text, and submit.

8. **Report back** to the user that it's posted, including the review URL if Trustpilot provides one after submission.

## Notes

- This skill is for genuine reviews of experiences the user actually had — it's meant to save them the effort of writing it up, not to generate fake, incentivized, or exaggerated reviews. If what the user describes doesn't sound like a real first-hand experience, ask before proceeding.
- If Trustpilot's page structure or flow doesn't match what's described above, adapt sensibly but stay within the domain lock and confirmation requirement — those two rules are non-negotiable.
