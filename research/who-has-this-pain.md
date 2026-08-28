# Agent 1 — Who Has This Pain

## Method (searches used: 12, pages read: 15)

Both hard limits were hit (12/12 web searches, 15/15 page fetches). A significant environmental obstacle shaped this research: **reddit.com and old.reddit.com are blocked outright for direct page fetching** ("Claude Code is unable to fetch from old.reddit.com" / "from www.reddit.com"), and the web-search tool's `site:reddit.com` queries did not surface actual Reddit thread URLs or raw snippets — they returned AI-synthesized summaries pointing to law-clause databases (lawinsider.com), Substack posts, and community forums instead of Reddit itself. This means the plan to pull directly from r/legaladvice, r/freelance, r/smallbusiness, r/personalfinance, r/Tenant, and r/landlord was not executable in this environment. I pivoted to other fetchable public forums/communities explicitly permitted by the brief: Adobe's official user community, Blind (teamblind.com), and freelancer Substack blogs written by named practitioners recounting real, specific incidents. I dropped one gym-membership Reddit anecdote (Blink Fitness cancellation complaint) that appeared only inside an AI-search summary of an aol.com article, because when I fetched that exact aol.com URL directly it returned a 404 — I could not verify it against a live source, so per the guardrails I discarded it rather than cite a dead link.

## Findings

### Finding 1 — Freelancer hit with a subscription auto-renewal charge with no warning
- **Quote:** "They say they send out a notice stating information about renewal, must have forgot all of us because thats a total lie, next they start charging more just draft from your bank account without the price increase or amount notice."
- **Source:** https://community.adobe.com/t5/account-payment-plan-discussions/beware-of-adobe-cloud-auto-renewals/m-p/9185623
- **Who:** Consumer/creative professional using Adobe Creative Cloud as a paid tool (username "Bob224732")
- **Contract type:** SaaS Terms of Service / subscription agreement (Adobe Creative Cloud auto-renewal terms)
- **What bit them:** The auto-renewal clause let Adobe charge their bank account for a renewed term (at a higher price) without the notice they believed they were promised, and they say they were hit with a cancellation fee trying to get out of it.
- **Confidence:** high — page fetched directly, quote verified verbatim on the live page, dated July 6, 2017.

### Finding 2 — Freelance creators intimidated for years by a non-compete clause buried in a standard contract
- **Quote:** "I've had a number of young creators come to me over the years who were so intimidated by this clause" [that] "the creators had turned down work repeatedly for fear of violating this agreement"
- **Source:** https://colleendoran.substack.com/p/the-none-compete-clause
- **Who:** Freelance comic book writer/artist (Colleen Doran, a working professional in the industry) describing the experience of other freelance creators who came to her for advice
- **Contract type:** Freelance/creative-work contract containing a non-compete clause
- **What bit them:** A non-compete clause with no clearly defined geographic or competitive scope was buried in routine contracts; several young freelancers didn't understand its limits and turned away paying work for years out of fear of violating it. Doran also describes one client attempting to enforce a non-compete years after a brief, minor engagement had ended.
- **Confidence:** high — page fetched directly, quotes verified verbatim, named author, no exact date on the underlying incidents but the post itself is a first-hand professional account.

### Finding 3 — Freelancer regrets ignoring contract/client red flags out of financial desperation
- **Quote:** "sadly, many of them I saw but ignored because I was desperate for work and then regretted every decision I'd ever made for the entire time I worked with them"
- **Source:** https://nobullshitfreelancing.substack.com/p/10-red-flags-to-look-out-for-in-potential
- **Who:** Freelancer (blog author, writing under the "No Bullshit Freelancing" byline)
- **Contract type:** Freelance client agreement (general — red flags in contract/working terms, not one named clause)
- **What bit them:** She saw warning signs in how a client's terms/behavior were set up before signing but proceeded anyway due to needing the income, and says she regretted the arrangement for the entire engagement.
- **Confidence:** medium — verified verbatim on a direct fetch, but the harm described is about overall client/contract red flags rather than one specific clause she didn't notice, so it's a slightly looser fit to the "didn't understand a clause" pain point than Findings 1–2.

### Finding 4 — Renter nearly signed a lease giving the landlord no-notice entry rights
- **Quote:** "Landlord or anyone authorized by Landlord may peacefully enter the Property at reasonable times without first attempting to contact Tenant and without notice to: (1) survey or review the Property's condition and take photographs..." — and the poster's own reaction: "I was about to sign the lease agreement and noticed the below clause, which I was concerning to me...I'm inclining towards walking away from it."
- **Source:** https://www.teamblind.com/post/renting-landlord-access-without-notice-axnu2sce
- **Who:** Renter/tech-industry professional (poster tagged as a Google employee on Blind, username "skidj"), posted April 10, 2022
- **Contract type:** Residential lease agreement
- **What bit them:** A no-notice landlord-entry clause was sitting in the lease in plain legal language; the poster only caught it by reading closely right before signing, and other commenters on the thread confirmed this clause is common and that most renters would sign without noticing it or negotiating it out.
- **Confidence:** medium — quotes verified on a direct fetch, dated. Important caveat: this person caught the clause before signing and did not sign it — it's evidence of the near-miss/anxiety this class of clause causes, not a story of someone who was actually harmed after signing.

### Finding 5 — Non-compete/retention contract locking in an employee, described secondhand
- **Quote:** "TCS is like that! They made my current gf's husband join and asked him to sign a contract to not leave for a year"
- **Source:** https://www.teamblind.com/post/non-compete-clauses-are-finally-being-called-out-uh0byfzb
- **Who:** Anonymous professional on Blind ("Meta finance ai"), posted July 7, 2025, describing a family member's spouse
- **Contract type:** Employment retention/non-compete-style contract
- **What bit them:** The person was made to sign a one-year no-leave commitment as a condition of joining, described by the commenter as a known pattern at that company.
- **Confidence:** medium/low — quote verified verbatim on a direct fetch, but it is secondhand (poster describing someone else's situation, not their own), with no detail on whether the signer understood the clause or on what harm actually followed.

## Patterns I noticed across these

- In every case, the damaging clause was standard, boilerplate-sounding contract language (auto-renewal terms, non-compete boilerplate, landlord-access boilerplate) rather than an unusual or obviously predatory term — the harm comes from *not registering* an ordinary-looking clause, not from exotic legal traps.
- Financial desperation/urgency (needing the freelance income, needing to secure the apartment) is repeatedly cited as the reason people signed anyway even when something felt off.
- Non-compete clauses recur across very different contexts (freelance creative work, employment) as a clause type people say they did not understand the scope or duration of until it was invoked against them or someone they know.
- Where someone *did* catch a risky clause (Finding 4), it was only because they happened to read closely right before signing — several commenters on that same thread said most people wouldn't have noticed it at all, reinforcing that the "catch" is the exception, not the rule.

## What I could not find

- **No direct Reddit content at all.** Both the search tool and the fetch tool were effectively unable to surface or retrieve actual Reddit posts/comments in this environment (reddit.com and old.reddit.com fetches were blocked outright; `site:reddit.com` searches returned non-Reddit sources). This is a hard environmental limitation, not an absence of relevant Reddit discussion — r/legaladvice, r/freelance, r/smallbusiness, r/personalfinance, r/Tenant, and r/landlord almost certainly contain many more relevant, rich firsthand stories that I simply could not access.
- **No Twitter/X threads** — I did not find any accessible, quotable X/Twitter posts on this topic within budget; I did not get to spend a dedicated search on X specifically before hitting the search cap.
- **No Hacker News threads** — not reached within the search/fetch budget.
- **No BBB or ConsumerAffairs-style formal complaint-board entries** with verbatim, dated, named complaints — searches aimed at gym-membership and small-business contract complaints returned regulatory press releases and legal-explainer content instead of individual complaint text (e.g., the NY AG press release on a Queens gym lawsuit describes violations in aggregate, with no direct consumer quotes).
- **No small-business owner voice at all in a genuinely first-person, sourced way** — I found only secondary/regulatory material (personal-guarantee clause explainers, gym-membership regulatory actions) with no small-business owner directly quoted describing being personally bitten by a contract clause.
- **No renter who was actually harmed after signing** (only a near-miss, Finding 4) — I did not find a sourced, verbatim account of a tenant who signed and then suffered a concrete loss (e.g., forfeited deposit, illegal fee) from a clause they missed.
- **The one gym-membership/auto-renewal "trap" anecdote I found (Blink Fitness cancellation story) was dropped** because its only source (an aol.com article referenced in a search summary) returned a 404 when fetched directly — I could not verify the quote against a live page, so I did not include it despite it being thematically on point.
