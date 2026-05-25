# Subscriptions and billing reference

Auto-renewal subscriptions are the highest-frequency FTC and state-attorney-general enforcement area in consumer privacy/contract law in 2024–2026. The Amazon Prime case ($2.5B FTC settlement), Adobe (DOJ referral, ~$1B disgorgement risk), Uber (April 2025 FTC complaint), LA Fitness (August 2025 FTC complaint), and dozens of state AG actions all turned on the same things: **disclosures not "clear and conspicuous" enough**, **consent that wasn't expressly given**, and **cancellation flows that were harder than signup**.

Load this reference at Phase 3 of the workflow whenever the product has any auto-renewing subscription, free trial, or recurring charge.

---

## 1. The federal floor — ROSCA

The **Restore Online Shoppers' Confidence Act** (15 U.S.C. §§ 8401–8405) has been the federal backstop on negative-option marketing since 2010. ROSCA didn't go away when the FTC's 2024 Click-to-Cancel Rule was vacated; it still applies and the FTC continues to enforce it under § 5 of the FTC Act.

### ROSCA's four requirements:

1. **Clearly and conspicuously disclose all material terms** before obtaining billing information — total cost, billing frequency, length of contract, what auto-renewal means
2. **Obtain express informed consent** before charging — affirmative; pre-checked boxes don't count; silence doesn't count
3. **Provide a simple cancellation mechanism** — at minimum, available through the same medium the consumer used to enroll
4. **Identify the seller** clearly

**Penalties:** up to **$53,088 per violation**.

### What "clear and conspicuous" means (current 2025 interpretation):

- **Unavoidable** — visible without requiring the consumer to take action (no hovering, no clicking, no scrolling past)
- **In plain language**, font size and color easily readable
- **Immediately before the consumer is asked to consent**
- **Hyperlinks to terms are NOT sufficient** — the material terms must be on-screen

### What "express informed consent" means:

- Consumer affirmatively agrees to the *negative option* terms separately from the other terms
- Pre-checked boxes don't count
- Bundling consent for the negative option with consent for other terms doesn't count
- Surrounding content must not "interfere with, detract from, contradict, or otherwise undermine" consent

> Sources: [ROSCA — 15 U.S.C. §§ 8401–8405](https://www.ftc.gov/legal-library/browse/statutes/restore-online-shoppers-confidence-act); [DLA Piper — Click-to-cancel lives on under ROSCA and Section 5 (September 2025)](https://www.dlapiper.com/en/insights/publications/2025/09/click-to-cancel-lives-on-under-rosca-and-section-5).

---

## 2. The vacated Click-to-Cancel Rule (and why it still effectively applies)

The FTC adopted its **Negative Option Rule** (popularly called "Click-to-Cancel") on October 16, 2024. The Eighth Circuit vacated it in **July 2025** in *Custom Communications, Inc. v. FTC* — finding that the FTC's failure to conduct a preliminary regulatory analysis was a fatal procedural defect.

**Important:** the vacatur was on procedural (administrative-process) grounds, not because the substantive obligations were wrong. The FTC has since:
- Issued an **Advance Notice of Proposed Rulemaking (ANPRM)** in **March 2026** to revive the Rule
- Continued to bring enforcement actions under ROSCA + FTC Act § 5 with the same theories

**Practical effect:** the substantive disclosures, consent requirements, and "as easy to cancel as it was to sign up" requirement are still enforced, just through ROSCA + § 5 rather than a freestanding rule. The skill should design ToS as if Click-to-Cancel were in force.

> Sources: [Latham & Watkins — Eighth Circuit Vacates FTC's Click-to-Cancel Rule Days Before Compliance Deadline](https://www.lw.com/en/insights/eighth-circuit-vacates-ftc-click-to-cancel-rule-days-before-compliance-deadline); [WilmerHale — Eighth Circuit Vacates the FTC's "Click to Cancel" Rule, but Federal and State Regulators Likely to Remain Active](https://www.wilmerhale.com/en/insights/client-alerts/20250801-eighth-circuit-vacates-the-ftcs-click-to-cancel-rule-but-federal-and-state-regulators-likely-to-remain-active); [Jones Day — FTC Revives Click-to-Cancel Rule (May 2026)](https://www.jonesday.com/en/insights/2026/05/ftc-revives-clicktocancel-rule-new-risks-for-subscription-businesses).

---

## 3. California ARL — the most stringent state law

The California Automatic Renewal Law (Cal. Bus. & Prof. Code § 17600 et seq.) is the most-litigated state subscription law in the country. The **AB-2863 amendments** (effective **July 1, 2025**) tightened it significantly.

### What CA ARL (post-AB-2863) requires:

**Scope expansion:**
- **Free trials are now within scope** — both "free-to-pay conversions" and post-trial auto-renewal subscriptions
- **All misrepresentations and omissions** about the transaction are actionable, not just renewal-specific ones

**Disclosure requirements:**
- The automatic-renewal or continuous-service offer terms must be **clear and conspicuous** before obtaining consent
- The terms must be **immediately adjacent to** the consent button
- **Express affirmative consent** — separate from other terms; no pre-checked boxes; bundling doesn't work
- **Records of consent must be retained for 3 years or 1 year after termination**, whichever is longer

**Cancellation requirements ("click to quit"):**
- The cancellation mechanism must be **in the same medium** the consumer used to sign up
- Online signup → online cancellation must be available
- The cancellation flow must be available **without unreasonable delay or steps** (no "talk to a sales rep" requirement, no multi-step retention flow with traps)

**Annual reminder:**
- For continuous-service contracts with a **renewal period of one year or longer**, send an annual reminder by email **15 to 45 days before each renewal**
- The reminder must include: the price, the billing frequency, the renewal date, and instructions on how to cancel

**Price change consent:**
- Material changes (e.g., a price increase) require **affirmative consent** OR an opportunity to cancel before the change takes effect
- The change notice must be clear and conspicuous

**Free trial reminders:**
- Before charging at the end of a free trial, send a reminder
- Disclose the date the trial converts and the post-trial price

> Sources: [Cal. Bus. & Prof. Code § 17600](https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?lawCode=BPC&division=7.&title=1.7.&part=3.&chapter=1.); [California's Latest Automatic Renewal Law Amendments Take Effect in July 2025 (KTS Law)](https://ktslaw.com/en/Insights/Alert/2024/10/California-Latest-Automatic-Renewal-Law-Amendments-Take-Effect-in-July-2025); [Wilson Sonsini — California Amends Automatic Renewal Law (Again)](https://www.wsgr.com/en/insights/california-amends-automatic-renewal-law-again.html).

### Drop-in language for the master template:

The master template § 7.2 (clear-and-conspicuous), § 7.3 (cancellation), § 7.4 (annual reminder), § 7.5 (price changes) implement all of these.

---

## 4. New York — S-3008 amendments

New York General Business Law § 527-a was substantially amended by **S-3008** to require:

- **Express affirmative consent** to auto-renewal
- **Annual reminder** (15–45 days before renewal) for renewals over 1 year
- **Price-change consent**: businesses raising subscription prices must either obtain affirmative consent OR let the consumer cancel within **14 days of the first charge at the new price for a pro-rata refund**
- **Cancellation in the same medium** as signup
- Email reminder before free-trial conversion

The skill should treat NY as essentially aligned with CA on all the headline requirements.

> Source: [Kaplan, Belsky, Hilfer LLP — Auto-Renewal Subscriptions Face New Legal Requirements in NY](https://kbhilferlaw.com/auto-renewal-subscriptions-face-new-legal-requirements-in-ny/).

---

## 5. Other state ARLs — what's different

| State | Statute | Key features beyond ROSCA |
|---|---|---|
| California | Cal. Bus. & Prof. Code § 17600 | Most stringent (see § 3 above) |
| New York | GBL § 527-a | Same as CA on most issues; pro-rata refund for unconsented price increases |
| Illinois | 815 ILCS 601/1 | Affirmative consent; annual reminder for renewals > 1 year |
| Oregon | ORS 646A.295 | Affirmative consent; cancellation in same medium; HB 3457 (2023) expanded coverage |
| Vermont | 9 V.S.A. § 2454a | Affirmative consent; annual reminder |
| District of Columbia | D.C. Code § 28-3905(g-1) | Notice 1–7 days before free trial conversion |
| Connecticut | Conn. Gen. Stat. § 42-126b | Affirmative consent; cancellation as easy as signup |
| Florida | Fla. Stat. § 501.165 | Cancellation in same medium; renewal notice for contracts > $30 |
| Hawaii | HRS § 481-25.5 | Renewal notice for terms > 1 month |
| Massachusetts | M.G.L. c. 93 § 14L | Reminder before auto-renewal |
| Minnesota | Minn. Stat. § 325F.661 | Reminder for renewals > $100 / 12 months |
| Mississippi | Miss. Code § 75-2-211 | Reminder for terms > 12 months |
| Missouri | Mo. Rev. Stat. § 407.300 | Affirmative consent |
| Nevada | Nev. Rev. Stat. § 598.0913 | Affirmative consent; cancellation as easy as signup |
| New Mexico | N.M.S.A. § 57-12-22 | Affirmative consent; cancellation as easy as signup |
| North Carolina | N.C. Gen. Stat. § 75-41 | Reminder for renewals > 12 months |
| North Dakota | N.D. Cent. Code § 51-39-04 | Reminder for renewals > 12 months |
| Tennessee | Tenn. Code § 47-18-505 | Reminder for renewals > 12 months |
| Utah | Utah Code § 13-42-201 | Reminder for renewals > 60 days |
| Virginia | Va. Code § 59.1-207.45 | Reminder for renewals > 60 days |
| Washington | RCW § 19.350 | Reminder for renewals > 60 days |

**Drafting strategy for the skill:** Apply California's rules (affirmative consent, annual reminder for renewals ≥ 1 year, same-medium cancellation, price-change consent) as the floor for all U.S. consumers. This satisfies all of the state laws above without requiring per-state ToS variations.

> Sources: [Faegre Drinker — Automatic Renewal State Laws Charts](https://www.faegredrinker.com/-/media/files/insights/automatic-renewal-state-laws-charts-overview-w0205738.pdf); [Mayer Brown — Automatic Renewal State Laws](https://www.mayerbrown.com/-/media/files/perspectives-events/publications/2022/07/automatic-renewal-state-laws.pdf); [Dentons — Navigating Auto-Renewal Laws: 2024 Year-End Recap and 2025 Action Plan](https://www.dentons.com/en/insights/alerts/2024/december/31/navigating-auto-renewal-laws-2024-year-end-recap-and-2025-action-plan).

---

## 6. App Store auto-renewal — Apple Review Guideline 3.1.2

Apple has its own auto-renewal rules under **App Store Review Guideline 3.1.2**:

- Auto-renewing subscriptions are the only IAP type that can renew automatically
- The subscription **title, length, and price** must be displayed at purchase
- **Content or services delivered** must be clearly described
- The **functional value** of the subscription must be available across the user's iOS devices
- **Links to Privacy Policy and Terms of Use** must be displayed at purchase
- Cancellation must be possible via **iOS Settings → [user's name] → Subscriptions** (Apple handles this automatically; the developer doesn't need to build it)

**Apple is the merchant of record for IAP subscriptions.** The Terms of Service must reflect this (master template § 7.9).

---

## 7. Google Play subscriptions

Google Play Console requires similar disclosures for in-app subscriptions. Google handles cancellation through the Play Store (Profile → Payments & subscriptions → Subscriptions). The ToS should reflect that the Play Store, not the developer, is the merchant of record.

---

## 8. Web / Stripe / Paddle subscriptions

For subscriptions sold through the developer's own website (not through an app store):

- The developer (not the app store) is the merchant of record
- The developer is responsible for compliance with ROSCA + state ARLs
- Stripe, Paddle, Chargebee, etc. are payment processors — they don't shield the developer from compliance obligations

**Cancellation flow** for web subscriptions must be in the **same medium** — i.e., a web-based cancellation form available without sign-in barriers, or a clear "Cancel my subscription" button in the user's account.

**Failure-of-payment grace period** — typically 7–30 days; reasonable in most US states. Be explicit about how long.

---

## 9. EU / UK consumer rights — the 14-day withdrawal right

Under the **EU Consumer Rights Directive** (2011/83/EU) and the **UK Consumer Contracts (Information, Cancellation and Additional Charges) Regulations 2013**, consumers in the EU and UK have a **14-day right of withdrawal** for distance-purchased goods and services — *unless* they expressly consent to immediate delivery of digital content and acknowledge that doing so waives the right.

For subscription services:
- **The 14-day withdrawal right applies** to the subscription
- But if the consumer expressly consents to immediate access (which is typical for subscriptions), they waive the right of withdrawal *for content already delivered*
- The next billing cycle is a new contract for purposes of the withdrawal right

Master template § 9 implements this.

---

## 10. The 10 most common ToS subscription mistakes

Avoid these:

1. **Cancellation only by email or phone.** If signup is online, cancellation must be online. Period.
2. **Pre-checked auto-renewal box.** Not "express affirmative consent." Violates ROSCA, CA ARL, NY S-3008.
3. **Burying the auto-renewal disclosure in the ToS.** Material terms must be on-screen at purchase, not in a linked-to ToS.
4. **No annual reminder.** Required by CA ARL and NY for renewals ≥ 1 year, with email 15–45 days before renewal.
5. **Price increase without consent or cancel option.** Violates CA ARL and NY.
6. **Trial converts to paid without warning.** CA ARL requires pre-conversion notice.
7. **Refund policy says "no refunds" without EU/UK 14-day carve-out.** Voidable under EU/UK consumer law.
8. **"Cancel anytime in your account settings" but the settings page makes the user navigate through 5 confirmation screens.** FTC dark-patterns enforcement.
9. **Different price than what's displayed at purchase.** Deceptive under FTC § 5.
10. **Apple IAP terms that contradict Apple's own subscription metadata.** App Store rejection.

---

## 11. ToS drafting checklist for subscriptions

Every subscription clause in the ToS must:

- [ ] Display **all prices** (per cycle, total cost for the period, applicable taxes)
- [ ] Display **billing cycle** and **auto-renewal nature** prominently
- [ ] Include **express affirmative consent language** ("by starting your subscription, you give us express affirmative consent to charge you on a recurring basis")
- [ ] Explain **how to cancel** in plain language with the actual UI path
- [ ] Explain the **cancellation effective date** (typically end of current billing cycle)
- [ ] Disclose the **refund policy** (or no-refund policy) with the EU/UK carve-out
- [ ] Disclose the **price change procedure** with notice period and right to cancel
- [ ] Disclose the **annual reminder** (for renewals ≥ 1 year)
- [ ] Disclose the **free-trial reminder** before conversion
- [ ] If through App Store/Play: identify the **app store as merchant of record** and link to the store's cancellation flow

The master template § 7 implements all of these.

---

## 12. Pre-flight checklist for subscriptions

For any subscription product, include in CHECKLIST.md:

- [ ] **Build the actual cancellation flow** in the same medium as signup. Web signup → web cancellation. In-app signup → in-app cancellation (handled by Apple/Google for IAP).
- [ ] **Configure the annual reminder email** to send 15–45 days before each annual (or longer-cycle) renewal
- [ ] **Configure the price-change notice** (30+ day notice before any price change takes effect, with affirmative-consent flow OR cancellation-with-pro-rata-refund flow)
- [ ] **Configure the trial-conversion reminder** (3–7 days before conversion)
- [ ] **Match the disclosures** in the App Store Connect subscription metadata to the ToS § 7
- [ ] **Retain records** of users' affirmative consent (timestamp, IP, version of terms, consent UI state) — for 3 years or 1 year after termination, whichever is longer (CA ARL)
- [ ] **Implement a 14-day refund right** for EU/UK consumers, with the express-consent-to-immediate-delivery waiver
- [ ] **Document the failed-payment retry process** (notice to user, grace period, suspension/downgrade)
- [ ] **Calendar regulatory updates** — FTC ANPRM is pending; new Click-to-Cancel rule may revive

---

## Sources

- [Restore Online Shoppers' Confidence Act (ROSCA) — 15 U.S.C. §§ 8401–8405](https://www.ftc.gov/legal-library/browse/statutes/restore-online-shoppers-confidence-act)
- [Cal. Bus. & Prof. Code § 17600 et seq. (California ARL)](https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?lawCode=BPC&division=7.&title=1.7.&part=3.&chapter=1.)
- [AB-2863 (2024) — California ARL amendments](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202320240AB2863)
- [NY GBL § 527-a (Auto-Renewal Law)](https://www.nysenate.gov/legislation/laws/GBS/527-A)
- [Apple App Store Review Guideline 3.1.2 — Subscriptions](https://developer.apple.com/app-store/review/guidelines/#subscriptions)
- [Latham & Watkins — Eighth Circuit Vacates FTC's Click-to-Cancel Rule](https://www.lw.com/en/insights/eighth-circuit-vacates-ftc-click-to-cancel-rule-days-before-compliance-deadline)
- [Faegre Drinker — Automatic Renewal State Laws Charts](https://www.faegredrinker.com/-/media/files/insights/automatic-renewal-state-laws-charts-overview-w0205738.pdf)
- [FTC v. Amazon (Prime case) — settlement](https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-secures-payment-and-relief-record-25-billion-deceptive-amazon-prime-enrollment)
- [Benesch — A New Era Of Auto-Renewal: A Closer Look at the New FTC and California Requirements](https://www.beneschlaw.com/insight/a-new-era-of-auto-renewal-a-closer-look-at-the-new-ftc-and-california-requirements/)
