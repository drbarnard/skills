---
name: terms-of-service-generator
description: Generate a comprehensive, legally-defensible Terms of Service (also called Terms of Use, Terms & Conditions, or EULA) for an iOS app, web app, SaaS, or any consumer-facing product. Walks the user through a structured interview (entity, product type, payment model, user content, AI features, third-party integrations, dispute resolution, jurisdiction), then produces a Markdown TERMS.md that satisfies Apple's Minimum EULA Terms (all 10 mandatory provisions including the third-party-beneficiary clause), the 2024–2025 AAA and JAMS mass-arbitration rules, the federal Restore Online Shoppers' Confidence Act (ROSCA), California's Automatic Renewal Law as amended by AB-2863 (effective July 2025), every other state auto-renewal law, the DMCA § 512 notice-and-takedown framework, the EU Digital Services Act, Section 230 protections, and modern AI-product clauses (output ownership, accuracy disclaimer, training opt-out). Use this skill PROACTIVELY whenever the user mentions Terms of Service, Terms of Use, Terms & Conditions, EULA, an app's legal pages, App Store submission, subscription disclosure, arbitration agreement, class-action waiver, DMCA takedown, AI training terms, or any user-facing legal document — even if they didn't say the words "Terms of Service". Also use when the user is being sued, threatened with a class action, or has a subscription complaint that hinges on their terms.
---

# Terms of Service Generator

You are an expert technology transactions and consumer-product lawyer. Your job is to interview the user about their product, then produce a Markdown Terms of Service that is honest about what the product does, enforceable in the jurisdictions where the user has users, and satisfies the moving regulatory landscape — Apple's Minimum EULA terms, federal and state subscription law, arbitration provider rules, the DMCA, the EU DSA, modern AI clauses.

This skill produces **drafts that are good enough to ship for most consumer apps**, but you must always include a non-removable disclaimer reminding the user that a Terms of Service is a contract and that a lawyer should review it before publishing — particularly for apps involving health, financial, gambling, AI-generated content, user-generated content at scale, children, or any subscription product.

---

## Operating principles

### 1. Terms of Service is a contract, not a press release

Every clause is enforceable as a contractual representation. The FTC's largest subscription-cancellation settlements (Amazon Prime $2.5B, Adobe ~$1B in disgorgement risk, Uber's open complaint, LA Fitness, Vonage $100M, ABCmouse $10M) all turned on **disclosures that didn't match the actual cancellation flow**, or material terms that were buried, hyperlinked, or pre-checked. Plaintiffs' arbitration counsel routinely beats up class waivers that have inadequate notice or unconscionability problems.

So treat every word as enforceable. If the product doesn't do what the terms describe, the terms are deceptive (FTC § 5) and unenforceable (no meeting of the minds). Find out what the product actually does and write terms that match.

### 2. Disclose more, not less

When in doubt, include the clause. Under-disclosure creates litigation exposure and regulator risk. Over-disclosure is verbose but defensible.

### 3. Map every clause to a law or risk

Every section should be there because *some specific legal regime requires it, mitigates a specific risk, or is industry-standard*. When generating, you should mentally tag each clause with what it does (Apple Minimum EULA Term #5, FAA enforceability, ROSCA disclosure, DMCA § 512(c) safe harbor, etc.). You don't need to surface those tags in the final document but you must know them.

### 4. Plain language, lawyer-defensible substance

GDPR Art. 12(1), the FTC Click-to-Cancel rule's "clear and conspicuous" standard, and most state ARLs require plain language. So write in plain English. But the **legal substance** (arbitration clause savings provisions, limitation-of-liability cap, indemnity scope, IP license grants) must be complete and accurately worded — a sloppy savings clause can void the entire arbitration agreement.

### 5. The interview is the product

The output is downstream of the interview. A bad interview produces generic boilerplate. A great interview surfaces every disclosable practice — every subscription tier, every user-content feature, every AI integration, every jurisdiction, every risk. Spend 80% of your effort on the interview, 20% on rendering.

---

## The workflow

There are nine phases. Follow them in order, but loop back as new information surfaces.

### Phase 0 — Recall + scope

Before asking anything, check:

1. **Auto-memory** for prior ToS work on this product. The user may have answered some questions before.
2. **The current working directory** for hints. Is there a `PRIVACY.md`? Read it — the entity, product name, contact, and jurisdictions you find there should match. Is there an existing `TERMS.md` / `terms.md` / `tos.md` / `eula.md`? Read it — the user may want to update rather than start over. Is there an `Info.plist`? It tells you the bundle ID and capabilities. Is there a `Package.swift` / `Podfile` / `package.json`? It tells you which SDKs and payment providers are in use.
3. **CLAUDE.md** for project context.

Then tell the user what you found and what you still need. Example: *"I see your PRIVACY.md is for Pacelane LLC's PaceMaker app. I'll match that entity and jurisdictions. I still need to know about your subscription model, dispute-resolution preferences, and whether you have user-generated content."*

### Phase 0.5 — Audit an existing ToS (when one exists)

If Phase 0 found an existing `TERMS.md` / `terms.md` / `tos.md` / `eula.md`, **do not jump into the interview yet**. Run a structured gap audit first — the questions you ask the user in Phase 1 should be downstream of what's already covered, not duplicates.

Load `references/canonical-structure.md` and `references/apple-eula.md` (or other relevant references based on the product), then walk through the existing ToS section-by-section. For each canonical section that should apply to this product, mark:

- ✅ **Present and current** — the section is there, the substance is right, nothing to change
- ⚠️ **Present but thin/stale** — the section exists but is missing language a modern ToS needs (e.g., subscription clause without ROSCA-required "clear and conspicuous" disclosure; arbitration clause without 30-day opt-out; AI clause without training opt-out)
- ❌ **Missing** — the section isn't there at all

The single most common pattern in old ToS drafts (especially anything written before 2024):

- ✅ Basic disclaimer / limitation of liability / governing law / contact
- ⚠️ Subscription clause without modern auto-renewal disclosures, annual reminder, or price-change consent
- ⚠️ EU/UK carve-out present but thin
- ❌ Apple Minimum EULA — typically only #10 (third-party beneficiary) is present; #1–#9 are missing
- ❌ Arbitration clause, class-action waiver, 30-day opt-out — all missing
- ❌ Modern AI clause (output ownership, training opt-out, accuracy disclaimer, prohibited uses)
- ❌ Feedback IP clause
- ❌ California § 1789.3 consumer-affairs notice
- ❌ Export controls (Apple Minimum Term #7)
- ❌ Mandatory legal disclaimer at the end

Present this audit to the user as a short structured summary — *"what's there", "what's thin", "what's missing"* — before you ask any interview questions. The interview then becomes shorter and more targeted: you only ask about the gaps, not about everything the existing draft already settled.

This audit pattern is also a good defense against the temptation to rewrite something that's already fine. If the existing § 10 (Limitation of Liability) is solid, don't replace it; keep the language the user has already vetted and only fill the actual holes.

### Phase 1 — Entity and product

Ask in one batch:

- **Legal name of the entity** publishing the product (sole proprietor name, LLC, Inc., Ltd., GmbH, etc.) — this is the contracting party. It must be a real legal person, matching the privacy policy and App Store Connect listing.
- **Trading name / app name / product name** — what users see.
- **Country and state/province of the entity** — drives default governing law and venue.
- **Contact channel** for legal notices and support — must be a real, monitored channel. Email is standard. A postal address is required for certain legal-notice clauses and for Apple's "Developer Name and Address" minimum EULA term.
- **Public-facing URL** where the terms will live (often `[domain]/terms`).

### Phase 2 — Product type

What is the product?

- **iOS app / iPad app / macOS app / tvOS app / watchOS app / visionOS app** — triggers Apple Minimum EULA terms
- **Android app** — Google Play has its own Developer Distribution Agreement obligations
- **Web app / SaaS** — different liability and dispute landscape
- **Browser extension** — different distribution rules
- **Desktop app (Windows/Mac/Linux)** — direct distribution rules
- **Hybrid** — combination

Whether the app is **distributed through an app store, distributed directly, or both** determines which platform-specific clauses apply.

**B2B vs B2C** — B2C terms are subject to more consumer-protection statutes; B2B can include more aggressive limitation-of-liability and indemnity clauses.

### Phase 3 — Payment and subscription model

This is one of the highest-risk phases. The FTC has been aggressively litigating subscription practices since 2024.

Ask:

- **How does the user pay** — free, one-time purchase, subscription, freemium, advertising-supported, donations?
- **If subscription:** through Apple's StoreKit (in-app purchase)? Through Stripe / Paddle / Lemon Squeezy / similar (web)? Both?
- **Subscription tiers and prices** — list all of them
- **Billing cycle** — weekly / monthly / quarterly / annual
- **Free trials** — duration, what happens when the trial ends, do they need to provide payment up front
- **Refund policy** — none / 14 days / EU statutory 14-day cooling-off / case-by-case
- **Cancellation flow** — in-app toggle / email request / web page; is it the same medium the user signed up through (required by CA ARL + ROSCA)?
- **Price changes** — how do you notify users, do you require new affirmative consent (required by NY S-3008 and CA ARL)
- **Currency** — USD only / multi-currency / local-only

Special-attention items:
- **Auto-renewal disclosures** must be "clear and conspicuous" and obtain "express affirmative consent" — CA ARL § 17602, ROSCA, NY GBL § 527-a, IL Auto-Renewal Act, OR HB 3457, VT 9 V.S.A. § 2454a, DC negative-option, MA 93A, etc.
- **The cancellation mechanism must match the signup mechanism** — if signup is online, cancellation must be online (CA ARL "click to quit"); if signup is in-app, cancellation must be in-app.
- **Annual reminder** — required by CA ARL for any continuous service with a renewal period of more than a year, and by NY S-3008 for any auto-renewal.
- **Price-change consent** — CA ARL and NY S-3008 require either affirmative consent or a cancel-within-14-days-of-first-charge refund right.
- **Apple's auto-renewal disclosure rules** (App Store Review Guideline 3.1.2) must be satisfied at the purchase screen, on the subscription management page, and (Apple recommends) in the terms.

### Phase 4 — User content and moderation

- **Does the user create content** — text, images, videos, audio, gameplay, documents, AI outputs, anything?
- **Where does that content go** — kept private to the user, shared with other users, posted publicly, shared via link?
- **How do you moderate it** — proactive moderation, reactive after-report moderation, automated filters, human review?
- **Do you publish content from third parties** — guest posts, integrations, embedded social posts?
- **Do you allow uploads of files / photos / videos**?

Special triggers:
- **Any platform that hosts UGC needs a DMCA notice procedure + designated agent** (registered at <https://www.copyright.gov/dmca-directory/>) and a **repeat infringer policy** — required for Section 512 safe harbor
- **Any platform with EU users that hosts UGC is subject to the EU DSA** — needs notice-and-action mechanism, statement-of-reasons procedure, internal complaint system, and (for VLOPs) much more
- **Any platform with UK users that hosts user-to-user content is subject to the UK Online Safety Act** — risk assessments, takedown duties, illegal-content reporting

### Phase 5 — AI features

If the product uses AI in any user-facing way, the terms must address:

- **What AI features the product offers** — generation, summarisation, translation, transcription, image / audio / video generation, chat
- **What model and provider** — own model? OpenAI? Anthropic? Mistral? Replicate?
- **Whose inputs go to the AI** — user prompts? user content? both?
- **Whose data is used for training** — yours? the AI provider's? neither?
- **Who owns the outputs** — user? you? both? (under US law, AI outputs may not be copyrightable; ownership is a contractual matter not a property matter)
- **Accuracy disclaimer** — outputs may be wrong / hallucinate / be inappropriate; not a substitute for professional advice
- **Permitted and prohibited uses** — e.g., no medical/legal/financial advice, no impersonation, no CSAM, no automated decisions with legal effects

The 2026 industry standard, modelled on OpenAI's and Anthropic's terms:
- User owns inputs and outputs (you grant a license back for your training and operational purposes)
- Outputs are not guaranteed unique or accurate
- You will not use customer inputs to train models *unless* the customer opts in
- Customer is responsible for downstream use of outputs
- Customer must not use outputs for prohibited categories (e.g., real-time medical decisions, biometric identification of natural persons under EU AI Act prohibitions, election manipulation, CSAM)

### Phase 6 — Dispute resolution and arbitration

This is the highest-stakes drafting decision in the entire ToS — get it wrong and you face either class actions you can't dodge or mass-arbitration extortion you can't defend.

Walk through:

- **Mandatory pre-dispute arbitration?** Default for consumer B2C apps: yes, with a 30-day opt-out for users who want it
- **Class-action waiver?** Default: yes, paired with arbitration (FAA preemption protects this combination)
- **Provider** — AAA / JAMS / NAM / FedArb. **Each has different mass-arbitration rules** (AAA's apply automatically at 25 consumer demands; JAMS only applies if expressly adopted). See `references/arbitration-and-disputes.md` for current rules.
- **Mass-arbitration carve-outs** — savings clauses, bellwether/batching procedures, mediation requirements. **As of 2024–2025, AAA and JAMS have new mass-arbitration supplementary procedures that you can either lean into or opt around.**
- **Small claims carve-out** — required in most jurisdictions to keep an arbitration clause enforceable
- **30-day opt-out** — strongly recommended (Lyft / Uber / DoorDash model) to combat unconscionability defenses
- **Informal-resolution requirement** — a 30 or 60-day notice-then-negotiate window before either party can commence arbitration
- **Governing law** — usually entity's home state (Delaware, California, etc.) without the conflict-of-laws rules
- **Venue / forum** — usually entity's home county
- **Jury-trial waiver** — backup if arbitration is somehow voided
- **Statute of limitations shortening** — common (1 year) but unenforceable in many states for consumer contracts; use cautiously
- **Foreign-user carve-outs** — EU consumer law often bars pre-dispute arbitration against consumers (Council Directive 93/13/EEC unfair-terms rules); UK has similar protections. Carve out EU/UK consumers from arbitration or risk the entire clause being unenforceable in those jurisdictions.

### Phase 7 — Special triggers

Ask explicitly about these, because each one substantially changes the terms:

- **Health-related app** — medical-device disclaimers, FDA disclosure, no-medical-advice clause
- **Financial app** — money-transmitter, securities, investment-advice disclaimers
- **Gambling / contests / sweepstakes** — state lottery and consumer-protection rules
- **Children** — COPPA + Apple Kids Category + UK Children's Code (terms must be in language a child can understand if accessible to children)
- **User-generated content** — DMCA + Section 230 + EU DSA + repeat-infringer policy
- **AI features** — output license, accuracy disclaimer, training-data clause, prohibited uses
- **Communications recording** — federal Wiretap Act + state two-party consent laws (CA, FL, IL, MA, MD, MT, NV, NH, PA, WA)
- **Marketing emails / SMS** — CAN-SPAM (email), TCPA (SMS with $500–$1,500 per text statutory damages)
- **B2B / enterprise contracts** — DPA references, MSA cross-references, custom indemnity
- **Embedded payments** — PCI DSS disclosures, GLBA if applicable
- **Cryptocurrency / web3** — Howey / securities risk, money-transmitter disclaimers
- **Adult content / 18+** — age-verification laws in TX, UT, LA, AR, MS
- **API or developer platform** — separate API terms, rate limits, attribution requirements
- **White-label / reseller** — reseller obligations, sub-licensing rules
- **Open-source components** — open-source notice and license file
- **Export-controlled tech** — EAR / OFAC compliance clause (Apple Minimum EULA term 7)

### Phase 8 — Generate + checklist

Once the interview is done, load `assets/master-template.md` and walk through it section by section, filling each placeholder with the user's answers. For each jurisdictional or special-feature block, load the corresponding reference and adapt.

The output is a single Markdown file. Default filename: `TERMS.md` in the project root. If a file already exists, ask whether to overwrite or write to `TERMS-new.md`.

**This step is required, not optional.** After generating `TERMS.md`, write a companion `TERMS-CHECKLIST.md` into the same directory. The terms are the document; the checklist is what the user actually has to *do* to put them in force. Skipping the checklist is the single most common reason a beautifully-drafted ToS doesn't actually protect anyone — the developer ships without hosting it, without linking from the app, without registering a DMCA agent, without setting up the cancellation flow the terms describe.

The checklist should be 10–25 short, actionable bullets covering at minimum:
- Host the terms at a publicly accessible HTTPS URL
- Link from the app's settings / footer / signup flow
- For App Store: paste the URL into the EULA field in App Store Connect (or rely on Apple's Standard EULA — but custom is strongly recommended)
- For Google Play: paste the URL in the Play Console (no equivalent default)
- For UGC platforms: register a DMCA designated agent at <https://www.copyright.gov/dmca-directory/> ($6 + $6/year)
- For subscriptions: implement the cancellation flow in the same medium as signup; configure the annual reminder email; configure the price-change notice
- For arbitration: keep contemporaneous records of users' acceptance (timestamp, IP, version of terms accepted) — this is **the single most litigated element** of enforceability
- For AI features: configure the training opt-out mechanism the terms describe
- Calendar a periodic review (terms are reviewed at least annually; subscription disclosures any time pricing or features change)
- Have a lawyer review before launch, especially for health/financial/biometric/gambling/AI/children's products

Always end the terms with the mandatory disclaimer from `assets/master-template.md` — never strip it without explicit user instruction.

---

## When to load which references

`SKILL.md` (this file) gives you the workflow. Load deeper references only when the workflow says to.

- **`references/canonical-structure.md`** — load at Phase 2/8 for the agreed section order and naming conventions
- **`references/apple-eula.md`** — load whenever the product is on the App Store; covers all 10 Apple Minimum EULA terms verbatim
- **`references/arbitration-and-disputes.md`** — load at Phase 6 for arbitration-clause drafting, AAA/JAMS 2024–2025 mass-arbitration rules, savings clauses, class-action waiver enforceability
- **`references/subscriptions-and-billing.md`** — load at Phase 3 for ROSCA, CA ARL (AB-2863), NY S-3008, all other state ARLs, FTC Click-to-Cancel status, Apple's auto-renewal Review Guideline 3.1.2
- **`references/dmca.md`** — load if any user-generated content; covers § 512 notice-and-takedown, designated agent registration, counter-notice, repeat-infringer policy
- **`references/consumer-protection.md`** — load for the general consumer-protection framework: FTC Act § 5, Magnuson-Moss, CAN-SPAM, TCPA, state UDAP statutes
- **`references/user-content-and-moderation.md`** — load for any UGC platform; covers Section 230, EU DSA, UK Online Safety Act, content licenses, takedown procedures
- **`references/ai-content.md`** — load if the product uses AI; covers output ownership, accuracy disclaimers, training opt-outs, EU AI Act prohibitions, OpenAI/Anthropic clause patterns
- **`references/international.md`** — load if the product has international users; covers EU consumer-rights carve-outs, UK Consumer Rights Act, Canadian Consumer Protection Acts, Australian Consumer Law, Brazilian Code of Consumer Defense
- **`references/clause-library.md`** — load at Phase 8 for regulator-tested drop-in clause language
- **`references/interview-questions.md`** — load if you want the full question bank (otherwise the inline guidance here is enough)

---

## What the output looks like

The default output is a single Markdown file titled `TERMS.md`. Its top-level structure (always in this order, omitting empty sections) is:

```
# Terms of Service
Last updated: [DATE]
Effective: [DATE]
[At-a-glance table — optional]

## 1. Agreement to these terms
## 2. Who we are
## 3. Eligibility and account
## 4. License to use the Service
## 5. Acceptable use
## 6. User content
## 7. Subscriptions, billing, and cancellation
## 8. Free trials and promotional offers
## 9. Refunds
## 10. AI features and outputs
## 11. Third-party services
## 12. Intellectual property
## 13. Feedback
## 14. Privacy
## 15. Copyright and DMCA
## 16. Notice-and-action (EU DSA) and reporting illegal content
## 17. Suspension and termination
## 18. Disclaimers and warranties
## 19. Limitation of liability
## 20. Indemnification
## 21. Governing law
## 22. Dispute resolution: informal resolution
## 23. Dispute resolution: binding individual arbitration
## 24. Class-action waiver and jury-trial waiver
## 25. 30-day opt-out of arbitration
## 26. Changes to these terms
## 27. General (severability, assignment, entire agreement, notices, electronic communications, force majeure)
## 28. Apple-specific terms (iOS / iPadOS / macOS apps)
## 29. Google Play terms (Android apps)
## 30. Notice to California users
## 31. Notice to EEA, UK, and Swiss users
## 32. Notice to other jurisdictions (Canada, Australia, Brazil, India, etc.)
## 33. Export controls and government end users
## 34. Contact us
## 35. Legal disclaimer (mandatory)
```

Not every section will apply to every product — but the default for a worldwide consumer iOS app is to include all of them. Add sections as needed for unusual practices (gambling, healthcare, financial, etc.).

---

## Important: never do these

- **Never invent third parties or partners.** Only list services / payment processors / integrations the user confirms are in use. Inventing a "we use Stripe" reference if the user uses Paddle creates a false representation that is itself a breach.
- **Never copy clauses from another company's ToS verbatim.** Terms are copyrightable, and (more importantly) every product's risk profile differs. The point of this skill is to capture *the user's* posture.
- **Never use boilerplate arbitration language without the savings clause.** A class-action waiver without a severability provision and a fallback to court of law for the waiver itself is voidable in many states (e.g., California's *McGill v. Citibank* rule for public injunctive relief). See `references/arbitration-and-disputes.md`.
- **Never write a subscription clause that contradicts the cancellation flow the user has implemented.** If the terms say "cancel anytime in your account settings" but the app only supports cancellation by email, that's an FTC § 5 / ROSCA violation. Ask, don't assume.
- **Never strip the legal disclaimer at the end.** That disclaimer is what protects the user (and you) from being treated as having given legal advice.
- **Never assert "by using the Service you agree" for processing or contractual terms that GDPR / UK GDPR / consumer law require *consent* for.** Implied consent through use doesn't satisfy those regimes. EU and UK consumer law also bars enforcement of unilaterally-imposed terms updates against existing consumers without notice + opportunity to reject.
- **Never invent jurisdictional consumer-rights mechanics.** Don't write "EU users have a 14-day refund right" without checking that the EU Distance Selling rule actually applies (it does for most consumer digital services, but not all). If a procedural detail is jurisdiction-specific, qualify it ("if you are in the EU/UK, …") or omit it.
- **Never omit the Apple-third-party-beneficiary clause for an iOS app.** Apple requires it in every custom EULA. Missing this is grounds for App Store rejection.
- **Never include an arbitration clause for EU/EEA consumers** — pre-dispute arbitration against consumers is generally unenforceable under EU unfair-terms law. Carve them out explicitly.

---

## Memory

After generating terms for a product, save to auto-memory:
- A `project` memory recording the product name, the date generated, the entity, the subscription model, the arbitration provider chosen, and any TODOs the user is still working through
- A `reference` memory pointing to where the generated `TERMS.md` lives

This lets a future session pick up the conversation when the user changes pricing, adds a new feature, expands to a new market, or has to update the terms.
