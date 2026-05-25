# Canonical ToS structure

This reference codifies the **canonical section structure** of a modern (2026-era) Terms of Service, synthesised from leading consumer apps' ToS (Apple, Google, Meta, Stripe, OpenAI, Anthropic, Spotify, Netflix, Notion, Substack), the App Store Review Guidelines, and the law landscape.

Load at Phase 2 (product type) and Phase 8 (generation) of the workflow.

---

## Why this structure

We surveyed the ToS of best-in-class consumer apps (Spotify, Netflix, OpenAI, Anthropic, Notion, Stripe, Apple Standard EULA, Google Terms of Service) and generators (iubenda, Termly, TermsFeed). The structure below combines:

- The classic "first principles" arc: scope → who → eligibility → license → conduct → content → payment → IP → disclaimers → liability → indemnity → dispute → general
- Apple's required EULA sections (consolidated in § 28)
- Mandatory regional notices (§ 30–32)
- Modern AI-product clauses (§ 10)
- DSA notice-and-action mechanism for EU UGC platforms (§ 16)

---

## Section list (in order)

| # | Section | Required by |
|---|---|---|
| 1 | Agreement to these terms | Best practice |
| 2 | Who we are (entity, contact) | Apple Minimum EULA #8; consumer law |
| 3 | Eligibility and account | Apple Minimum EULA #7; COPPA |
| 4 | Licence to use the Service | Apple Minimum EULA #2 |
| 5 | Acceptable use | Best practice; CSAM compliance |
| 6 | User content | If UGC — § 230, EU DSA |
| 7 | Subscriptions, billing, cancellation | If subscription — ROSCA, CA ARL, NY GBL § 527-a, Apple Guideline 3.1.2 |
| 8 | Free trials and promotional offers | If trials — ROSCA, CA ARL |
| 9 | Refunds | Consumer law, EU 14-day right |
| 10 | AI features and outputs | If AI — best practice, EU AI Act |
| 11 | Third-party services | Best practice |
| 12 | Intellectual property | Apple Minimum EULA #6 |
| 13 | Feedback | Best practice |
| 14 | Privacy | Best practice (cross-ref to privacy policy) |
| 15 | Copyright and DMCA | If UGC — 17 U.S.C. § 512 |
| 16 | Notice-and-action (EU DSA) | If UGC + EU users — DSA |
| 17 | Suspension and termination | Apple Minimum EULA; best practice |
| 18 | Disclaimers and warranties | Apple Minimum EULA #4; UCC Article 2 |
| 19 | Limitation of liability | Apple Minimum EULA #4; best practice |
| 20 | Indemnification | Apple Minimum EULA #5–6 |
| 21 | Governing law | Best practice |
| 22 | Dispute resolution: informal | Best practice |
| 23 | Dispute resolution: arbitration | FAA, mass-arb defense |
| 24 | Class-action waiver, jury-trial waiver | FAA, *Concepcion* |
| 25 | 30-day arbitration opt-out | Unconscionability defense |
| 26 | Changes to terms | Best practice; EU consumer law |
| 27 | General (severability, etc.) | Best practice |
| 28 | Apple-specific terms | Apple Minimum EULA — all 10 |
| 29 | Google Play terms | Google Play Developer Distribution Agreement |
| 30 | Notice to California users | CA-specific |
| 31 | Notice to EEA/UK/Swiss users | EU + UK + Swiss consumer law |
| 32 | Notice to other jurisdictions | Canada (incl. Quebec), Australia, NZ, Brazil, India, JP, KR |
| 33 | Export controls + government end users | EAR, OFAC, FAR/DFARS |
| 34 | Contact us | Best practice; Apple Minimum EULA #8 |
| 35 | Legal disclaimer | Our own protection |

---

## What's different from the privacy policy structure

Where the privacy policy is **descriptive** (here's what we collect; here's why; here's how to exercise rights), the ToS is **contractual** (here's what you agree to do; here's what we agree to do; here's what happens if we disagree). That difference drives:

- Heavier emphasis on dispute-resolution mechanics (§§ 21–25)
- Heavier emphasis on disclaimers and liability limits (§§ 18–19) — bold ALLCAPS for visibility
- Mandatory regional carve-outs (§§ 30–32) — preserves enforceability across jurisdictions
- Required Apple-specific section (§ 28)

---

## Skill heuristic for which sections to include

| User scenario | Include sections |
|---|---|
| Simple paid iOS app, no UGC, no AI, no subscription | 1–5, 9, 11–14, 17–28, 30–32, 33–35 |
| iOS subscription app with AI, no UGC | 1–5, 7–14, 17–28, 30–32, 33–35 |
| Consumer app with UGC | 1–6, 9, 11–17, 18–28, 30–32, 33–35 (add 15, 16 if EU) |
| Full consumer app: subscription + UGC + AI + iOS + Android + web | All sections |
| B2B SaaS, no UGC, no subscription | 1–5, 9, 11–14, 17–28, 30–32, 33–35 |
| B2B SaaS with AI | Add 10 |

---

## Modern features to consider including

- **At-a-glance summary table** at the top — readability + EU DSA spirit (master template optional)
- **Layered ToS** — short consumer-facing summary + full ToS link
- **Effective date** + "Previous versions" link — transparency
- **In-app acceptance log** — for proving acceptance in arbitration or litigation (this is operational, not a ToS clause)
- **Material change notice** — at least 30 days, with right to cancel (master template § 26)
- **AI features section** — § 10 (when relevant)
- **DSA notice-and-action** — § 16 (when relevant)
- **Print-friendly version** — for download

---

## What every modern ToS should AVOID

- **"By using the Service, you agree to all current and future terms"** — unilateral amendment without notice is voidable
- **Single global mandatory-arbitration clause without EU carve-out** — void in EU
- **"We may change these terms at any time"** — vague; EU requires 30-day notice
- **All-caps walls of text everywhere** — reserve ALLCAPS for disclaimers and liability caps
- **Loser-pays attorneys' fees in consumer contracts** — voidable in many US states
- **Statute-of-limitations shortening below 1 year** — voidable in many states
- **Pre-checked auto-renewal box** — ROSCA / CA ARL violation
- **Cancellation only by phone/email when signup is online** — ROSCA / CA ARL violation
- **"All sales final"** without EU 14-day carve-out
- **Forum selection in remote venue** — voidable on unconscionability
- **No DMCA agent contact** for UGC platforms

---

## Versioning convention

```
Last updated: YYYY-MM-DD
Effective date: YYYY-MM-DD

## Previous versions

| Effective | Summary of changes |
|---|---|
| 2026-05-24 | Initial publication |
| 2026-07-15 | Added AI features section (§ 10); updated arbitration provider |
| 2026-10-01 | Subscription price change ($9.99 → $11.99/month); 30-day notice provided |
```

---

## Length expectations

A well-drafted modern ToS for a consumer app is **3,000–9,000 words** depending on complexity:

| App type | Typical word count |
|---|---|
| Simple paid app, no UGC, no subscription | 3,000–4,500 |
| iOS subscription app, no UGC | 5,000–7,000 |
| iOS subscription app + AI + worldwide | 7,000–9,000 |
| Full consumer platform (UGC + AI + subscription + multi-platform) | 8,000–12,000 |
| B2B SaaS (often shorter on consumer protections, longer on MSA-style terms) | 4,000–8,000 |

Don't pad. Don't strip. Use the section heuristic above and adjust for product specifics.
