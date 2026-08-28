# Redline — Discovery Research Summary

Synthesis of four parallel research agents. Source files:
[who-has-this-pain.md](who-has-this-pain.md) · [what-goes-wrong.md](what-goes-wrong.md) · [what-already-exists.md](what-already-exists.md) · [who-would-pay.md](who-would-pay.md)

**Bottom line up front:** The problem is real and well quantified. The *product as specified* rests on three assumptions that this evidence actively undercuts. Don't write the PRD yet — but not because the space is empty.

---

## Read this first: what this research can and cannot support

Reddit was inaccessible to every agent (reddit.com and old.reddit.com blocked for fetching; `site:reddit.com` searches returned synthesized summaries, not threads). That is where most first-person "I got burned by a clause" testimony lives.

The practical consequence: **the demand-side evidence is the weakest leg of this research, and it is the leg the whole hypothesis stands on.** Agent 1 returned 5 findings against a target of 8, and two of those five are a near-miss and a secondhand account. Agents 2–4 returned strong systemic data. So we have excellent evidence that *contracts harm people at scale* and thin evidence about *how individual people experience and describe that harm* — which is exactly the evidence you'd need to write a good PRD.

Treat every "could not find" below as "not found under these constraints," not "does not exist."

---

## 1. The three sharpest pain points

### A. A clause nobody explained causes years of self-inflicted loss — before it is ever enforced

> "I've had a number of young creators come to me over the years who were so intimidated by this clause [that] the creators had turned down work repeatedly for fear of violating this agreement."

— Colleen Doran, professional comics writer, describing freelancers who came to her for advice. Source: https://colleendoran.substack.com/p/the-none-compete-clause

This is the single most product-shaped finding in the whole corpus. The harm was not a lawsuit. It was **years of declined work caused by not understanding the scope of a clause they had already signed.** No lawyer gets hired for this, because the person doesn't know there's a question to ask. A tool that says "this non-compete is limited to X, you can take that job" delivers value at the exact moment a lawyer never gets called.

### B. Ordinary boilerplate charges your account, and the promised notice doesn't come

> "They say they send out a notice stating information about renewal, must have forgot all of us because thats a total lie, next they start charging more just draft from your bank account without the price increase or amount notice."

— Adobe Creative Cloud subscriber, Adobe official community forum, July 2017. Source: https://community.adobe.com/t5/account-payment-plan-discussions/beware-of-adobe-cloud-auto-renewals/m-p/9185623

Corroborated at scale: the FTC received **~70 negative-option complaints per day in 2024**, up from 42/day in 2021 — 100,000+ over five years. Source: https://www.ftc.gov/news-events/news/press-releases/2024/10/federal-trade-commission-announces-final-click-cancel-rule-making-it-easier-consumers-end-recurring

### C. The money loss is concentrated in freelancers, and it is severe

The Freelancers Union survey (n=5,358) found **50% had trouble getting paid in the prior year, 71% career-wide**, average loss **$5,968**, average wait **98 days**. The report quotes "Sonya W," a Texas web designer who **lost her house** after two clients failed to pay roughly $6,000 combined. Only **5% hired an attorney**; only **5% used small claims**. Source: https://www.onlabor.org/wp-content/uploads/2017/05/FU_NonpaymentReport_r3.pdf

Read the last two numbers carefully. They are the best evidence in this research that the incumbent solution (a lawyer) is unreachable for this segment. They are also, as noted in §5, the best evidence that this segment doesn't spend money on this problem.

---

## 2. Clause types that matter most, ranked

Ranked by **strength of evidence**, then harm severity. Tiers matter more than exact positions.

| # | Clause type | Evidence | Key number | Negotiable? |
|---|---|---|---|---|
| 1 | **Mandatory arbitration + class-action waiver** | Hard | In 53–99%+ of contracts across six consumer finance markets; used to block class actions 65% of the time; **fewer than 7%** of consumers with one knew they'd given up the right to sue | ❌ No |
| 2 | **Auto-renewal / negative option** | Hard | ~70 FTC complaints/day (2024), up 67% since 2021 | ❌ No |
| 3 | **Missing/weak payment terms (freelance)** | Hard | 50% unpaid-or-late in one year; avg loss $5,968; only 28% always use a written contract | ✅ Yes |
| 4 | **Non-compete / non-solicit** | Hard prevalence, no complaint data | ~18% of US workers (~30M people) | ⚠️ Sometimes |
| 5 | **Late fees / penalty fees** | Hard scale, thin complaint data | $14.5B in credit-card late fees in 2022, +28% YoY | ❌ No |
| 6 | **Unilateral amendment** ("we may change these terms") | Qualitative + real cases | Heartland retroactively added an arbitration clause *during* a pending class action; Ticketmaster rewrote its arbitration process mid-dispute | ❌ No |
| 7 | **Limitation of liability caps** | Qualitative | Courts have described them as "functionally exculpat[ing] service providers from their own wrongdoing" | ✅ Yes |
| 8 | **Personal guarantees** (commercial leases) | Qualitative, practitioner-only | Landlord can reach the owner's personal assets after business default | ✅ Yes |

Sources: CFPB 2015 arbitration study (https://files.consumerfinance.gov/f/201503_cfpb_factsheet_arbitration-study.pdf) · NACA 2024 Fine Print Traps (https://www.consumeradvocates.org/wp-content/uploads/2024/03/NACA_fineprinttraps_mostharm032024.pdf) · FTC noncompete rule (https://www.ftc.gov/news-events/news/press-releases/2024/04/ftc-announces-rule-banning-noncompetes) · CFPB late fees (https://www.consumerfinance.gov/about-us/newsroom/cfpb-bans-excessive-credit-card-late-fees-lowers-typical-fee-from-32-to-8/)

**Not found, despite looking:** frequency data for IP assignment / work-for-hire overreach, indemnification, fee escalators, and kill fees. IP assignment is a notable miss — it is central to the freelance use case and only SEO blog content supports it. Do not put it in a PRD as an evidenced problem.

**Look at the right-hand column.** That is the most important thing on this page. See §5.

---

## 3. Where existing tools are weak

**The enterprise tier is uniformly opaque and expensive.** Spellbook, Robin AI, LawGeex, and Ironclad all hide pricing behind "contact sales." Ironclad runs a reported $30K–250K/year; Robin AI $5K–80K/year. LegalOn's *"Individual"* tier — the closest anyone comes to self-serve — is **$550/month**, priced for a solo attorney's practice, not a renter.

**Reliability complaints persist even at the top of the market.** Robin AI users report the AI "often misunderstands the phrasing of legal theory"; Spellbook users say it "sometimes glitches and is prone to making mistakes, so you have to be vigilant." These are sophisticated legal buyers who are *paid* to catch errors. That is not a segment-specific problem you outrun with better prompting.

**LawGeex has 0 reviews on Capterra** despite being called a category leader in blog roundups — a closed enterprise sales motion with no grassroots presence. Source: https://www.capterra.com/p/170181/LawGeex/

**DoNotPay is the cautionary precedent, and it is aimed squarely at Redline's positioning.** 1.8/5 on Trustpilot (73% one-star), a **February 2025 FTC consent order over deceptive claims that its AI could substitute for a real lawyer**, and a California class action alleging unauthorized practice of law. Verbatim: *"charged me twice without ever getting access to use the service."* Sources: https://www.trustpilot.com/review/donotpay.com · https://www.ftc.gov/system/files/ftc_gov/pdf/DoNotPayInc-Complaint.pdf

**The real gap — and it is narrower than the hypothesis assumes.** No incumbent combines plain-English explanation + severity-ranked risk with the source sentence + counter-offer drafting + document-scoped Q&A at a mainstream, trusted, self-serve price. But see §5: two apps already ship most of that bundle.

---

## 4. Who would plausibly pay, and roughly what

**No stated willingness-to-pay evidence was found. None. That is the headline of this section.** Agent 4 searched for it directly and reports finding zero instances of anyone saying what they would pay for a tool like this. Everything below is a *lawyer-cost anchor* or a *revealed preference from an adjacent product* — neither is the same thing.

**What a lawyer charges today** (ContractsCounsel marketplace flat-fee averages — https://www.contractscounsel.com/b/lawyer-fees-for-contract-review):

| Contract type | Avg flat fee | Frequency of need |
|---|---|---|
| NDA | $181 | Occasional |
| Non-compete | $342 | Rare |
| Vendor agreement | $364 | Recurring |
| Freelance contract | $384 | **Weekly–monthly** |
| Employment contract | $420 | Every 2–5 yrs |
| Consulting agreement | $428 | Recurring |
| Residential lease | $295–457 | ~Annual |
| Commercial lease | $706–728 | Every 5–10 yrs |
| Franchise / FDD | $680 → $25,000+ | Once |

Average US lawyer rate is **$349/hour** (Clio, 2025 — https://www.clio.com/resources/legal-trends/compare-lawyer-rates/).

**What people actually buy in adjacent categories:** Rocket Lawyer $39.99/mo (bundled, recurring need) · LegalZoom $49–99/document (episodic need) · "AI Lawyer" consumer app from $11.99/mo · QwickContractReview $99 flat per review, explicitly targeting "entrepreneurs, small business owners, and freelancers" · **TermScout: AI-plus-human review for under $100/contract.**

**The structural read on pricing:** Rocket Lawyer succeeds as a subscription because it bundles a lifetime of legal needs. LegalZoom prices per document because its core need is episodic. Redline's need is episodic for renters, job candidates, commercial tenants, and franchise buyers — and recurring only for freelancers, agencies, and founders. **You cannot price both with one model.**

**Segments, ranked by pain × frequency:**

1. **Freelancers / contractors** — highest frequency, worst outcomes, *lowest ability to pay.* A $384 lawyer fee often exceeds the value of the gig itself.
2. **Startup founders / small agencies / solo consultants** — plausibly the best subscription fit (recurring vendor, SaaS, and client agreements at $364–428 per lawyer review). **Flagged as inference — Agent 4 ran no dedicated search here.** This is the most under-researched promising segment.
3. **Job candidates** — high stakes, enormous population, very low frequency. One-off pricing against a $342–420 anchor.
4. **Small business owners (franchise/supplier)** — highest stakes ($680–$25,000+), lowest frequency, most specialized.
5. **Residential renters** — validated pain, but see §5. Free competitors already exist.

**Roughly what:** the defensible read is **$29–99 per document** for episodic segments and **$15–39/month** for recurring ones — bracketed by TermScout/Qwick at ~$99 and the consumer AI-legal floor at ~$12/mo. **This is triangulation from adjacent pricing, not evidence.** Nobody in this research said they would pay anything.

---

## 5. What contradicts the hypothesis

Five findings cut against the product as specified. The first is the serious one.

### 🔴 1. Counter-offer drafting is worthless in exactly the contracts where harm is best evidenced

Look again at the "Negotiable?" column in §2. The clause types with the **hardest evidence** — arbitration (#1), auto-renewal (#2), late fees (#5), unilateral amendment (#6) — appear in **adhesion contracts**. Consumer ToS, credit cards, gym memberships, cell plans. You cannot counter-offer Adobe's terms. There is no counterparty who will read your redline.

The clauses you *can* negotiate — payment terms, liability caps, personal guarantees, some non-competes — sit in the segments with **thinner evidence and less money**.

So one of Redline's four pillars only functions in the half of the market with the weakest data and the poorest buyers. **This is the assumption to break first.** The other three pillars — plain-English summary, severity-ranked risk with the source sentence, document-scoped Q&A — survive intact in both halves.

### 🔴 2. The strongest freelance data describes the absence of a contract, not a misread one

Redline reads a document you were handed. But only **28% of freelancers always use a written contract**, and **21% have worked with clients who refused to sign one.** For a large share of the 50% who had trouble getting paid, the failure was *no contract at all* — a problem Redline structurally cannot touch. The $5,968 average loss is real; it is not all addressable by better reading.

### 🟠 3. Two apps already ship nearly this exact feature bundle, at consumer prices

**Pact** (usepact.org) offers clause-by-clause severity ratings, plain-English explanations, suggested replacement language, redline comparison, and document Q&A — at $4.99 for 5 tokens or **$49.99/year unlimited**. **LegalBoof** does much the same at $9.99/mo. Multiple near-identical App Store clones exist (Contract Analyzer AI, ContractClarifyAI, ContractShieldAI).

Both are **iOS-only, with no web or Android, and near-zero review volume** — which cuts both ways. It means no entrenched incumbent and a wide-open distribution lane. It also means people have built this and it has not obviously worked. Before the PRD, find out which.

### 🟠 4. The consumer price expectation for lease review may already be $0

**What's In My Contract?** offers a lease checker confirmed **free, no signup, results in seconds** (https://www.whatsinmycontract.com/lease-checker). ClearLease, GoLeazly, Contract Outlook, and ClearTerms occupy the same niche. And the true default competitor for everyone is **pasting the contract into ChatGPT or Claude for free.**

### 🟠 5. Regulatory exposure lands on the counter-offer feature specifically

DoNotPay's FTC consent order (Feb 2025) was about **claiming AI could substitute for a lawyer**. Summarizing a document is safe ground. Ranking risk severity is defensible. **Drafting a counter-offer for a user to send to a counterparty is the closest thing in the product to practicing law**, and it is the feature with the weakest market rationale (see #1). Two independent reasons point at the same feature.

---

## Does the evidence support building this?

**Yes for the problem. Not yet for this specification.**

What is genuinely established: contract harm is large, quantified, and regulator-documented. The incumbent solution is priced at $295–728 per document against a population that demonstrably cannot reach it — only 5% of stiffed freelancers hired a lawyer. Enterprise tools start at $550/month for an "individual" tier. That gap is real.

What is not established: that anyone will pay for software to close it. Zero willingness-to-pay evidence. Free competitors in the most obvious wedge. Two apps already shipping the feature set with no visible traction.

**Three things to resolve before the PRD:**

1. **Kill or keep the counter-offer.** It is undercut by §5.1 and §5.5 simultaneously. Test it against real users before it earns a place in the spec.
2. **Talk to 15 people in one segment.** Recommend founders/small agencies — the best-fitting segment in §4 and the *least researched*. Fifteen conversations will produce more decision-relevant signal than another twenty web searches, and web research has now been exhausted on the WTP question.
3. **Find out what happened to Pact and LegalBoof.** Download them. If they are good and still have no traction, that is the most important fact about this market. If they are bad, the lane is open.

**One thing this research changed:** the sharpest evidenced pain is not "I signed something bad." It is **Colleen Doran's freelancers, who turned down paying work for years because nobody ever told them what they had already signed.** That is a post-signature comprehension problem, not a pre-signature negotiation problem — and it is a different product from the one in the hypothesis.

---

### Research coverage and gaps

| Agent | Findings | Searches | Pages |
|---|---|---|---|
| 1 — Who has this pain | **5 / 8** ⚠️ | 12/12 | 15/15 |
| 2 — What goes wrong | 8 / 8 | 12/12 | 10/15 |
| 3 — What already exists | 8 / 8 | 12/12 | 9/15 |
| 4 — Who would pay | 8+ / 8 | 12/12 | 5/15 |

**Known blind spots:** no Reddit, HN, or X content (blocked) · no first-person small-business-owner account · no renter harmed *after* signing (only a near-miss) · no IP-assignment frequency data · musicians/authors segment not researched at all · Harvey, Kira, Luminance, Clearbrief, Loio, ClauseBase not researched · ftc.gov returned 403 throughout, so FTC figures are corroborated via secondary legal press rather than read from primary pages · a "$6,900 average contract review" figure was found and **deliberately dropped** as unsourceable.
