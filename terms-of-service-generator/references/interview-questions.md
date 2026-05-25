# Interview question bank

The full question bank for the terms-of-service-generator interview. Use the SKILL.md phase outline as the spine; pull questions from here when you need depth. Don't ask every question — adapt to what the user has already told you and skip the ones that don't apply.

Each question is paired with **why we ask** (in case the user pushes back), the **legal trigger** (which regime requires the answer), and **what to do with the answer**.

---

## Phase 1 — Entity and product

### Q1.1 — Legal name of the entity publishing the product
**Why:** The entity is the contracting party. It must be a real legal person, matching the privacy policy and App Store Connect listing.
**Use in:** Master template § 2.

### Q1.2 — Entity type and country of registration
**Why:** Determines default governing law and venue.
**Use in:** § 2, § 21.

### Q1.3 — Product name as users see it
**Use in:** Throughout.

### Q1.4 — Email for legal notices
**Use in:** § 2, § 25 (arbitration opt-out), § 28.8 (Apple Minimum EULA #8), § 34.

### Q1.5 — Postal address for legal notices
**Why:** Required by Apple Minimum EULA #8 (Developer Name and Address) and for legal service of process. If the user is a sole proprietor working from home, suggest a mail-forwarding service or PO box.
**Use in:** § 2, § 25 (arbitration opt-out), § 28.8, § 34.

### Q1.6 — URL where the ToS will live
**Use in:** Throughout, especially § 26 (changes), § 31 (EU notice).

---

## Phase 2 — Product type

### Q2.1 — What platforms?
- iOS / iPadOS / macOS / tvOS / watchOS / visionOS apps?
- Android app?
- Web app / SaaS?
- Browser extension?
- Desktop (Windows/Mac/Linux)?
**Use in:** Section selection — § 28 (Apple), § 29 (Google Play), platform-specific clauses.

### Q2.2 — Distribution channel
- Apple App Store?
- Google Play?
- Direct download?
- Enterprise distribution?
**Use in:** § 7.9 (merchant of record), § 28, § 29.

### Q2.3 — B2C or B2B?
**Why:** B2C triggers more consumer-protection statutes; B2B can use harder liability/indemnity language.
**Use in:** § 18, § 19, § 20 (liability and indemnity tone).

---

## Phase 3 — Payment and subscription

### Q3.1 — How does the user pay?
- Free
- One-time purchase
- Subscription
- Freemium (free + paid tier)
- Ad-supported
- Donation
**Use in:** § 7, § 8, § 9.

### Q3.2 — If subscription: through Apple StoreKit, Google Play Billing, Stripe/Paddle/Lemon Squeezy, or multiple?
**Use in:** § 7.9 (Apple/Google merchant of record), § 7.3 (cancellation paths).

### Q3.3 — Subscription tiers and prices
**Use in:** § 7.1 (subscription table).

### Q3.4 — Billing cycle (weekly / monthly / quarterly / annual)
**Use in:** § 7.4 (annual reminder if ≥ 1 year).

### Q3.5 — Free trials? Duration? Payment required up front?
**Use in:** § 8.1.

### Q3.6 — Refund policy?
- No refunds
- 14 days no questions
- EU 14-day statutory only
- Case by case
**Use in:** § 9.

### Q3.7 — Cancellation flow?
- In-app toggle (Apple/Google handle for IAP)
- Email request
- Web page
- Phone

**Pre-flight check:** the flow MUST be in the same medium as signup. If signup is web but cancellation is email-only, that's a ROSCA + CA ARL violation.
**Use in:** § 7.3.

### Q3.8 — Price-change procedure?
- Notify 30 days in advance with consent / cancel right
**Use in:** § 7.5.

---

## Phase 4 — User content

### Q4.1 — Does the user create / upload / post content?
- Text, images, video, audio, files, comments, gameplay, etc.
**Use in:** § 6 (UGC), § 15 (DMCA), § 16 (DSA).

### Q4.2 — Where does the content go?
- Private to user
- Shared with selected users
- Public
**Use in:** § 6.2 (license scope).

### Q4.3 — Moderation approach?
- Reactive (after report)
- Proactive (pre-screen)
- Automated filters
- Human review
**Use in:** § 6.4.

### Q4.4 — Do you embed/host third-party content?
- Guest posts
- Embedded social posts
- API-fetched content
**Use in:** § 11, § 15.

### Q4.5 — Worldwide users? EU users?
**Trigger:** EU DSA notice-and-action mechanism (§ 16), UK Online Safety Act compliance.

---

## Phase 5 — AI features

### Q5.1 — Does the product use AI in user-facing way?
- Generation (text, image, audio, video)
- Summarisation, translation, transcription
- Chat / assistance
- Search
- Code generation
**Use in:** § 10 inclusion.

### Q5.2 — What model and provider?
- OpenAI, Anthropic, Google Vertex, Mistral, Replicate?
- Or your own model?
**Use in:** § 10.1, § 10.3.

### Q5.3 — Whose data goes to the AI?
- User prompts only
- User prompts + user content
- User prompts + data about other users
**Use in:** § 10.2.

### Q5.4 — Training?
- Provider doesn't train on inputs (ZDR / paid API default)
- Provider trains by default with opt-out
- You train your own model on inputs?
**Use in:** § 10.3.

### Q5.5 — Output ownership?
- User owns outputs (industry standard)
- You own outputs
- Joint ownership
**Use in:** § 10.2.

### Q5.6 — Prohibited use list?
**Use in:** § 10.5 — adapt the master template list to product specifics.

### Q5.7 — Watermarking / provenance signals?
**Use in:** § 10.6.

---

## Phase 6 — Dispute resolution

### Q6.1 — Mandatory pre-dispute arbitration?
**Default for consumer B2C:** yes.
**Use in:** § 23.

### Q6.2 — Class-action waiver?
**Default:** yes, paired with arbitration.
**Use in:** § 24.

### Q6.3 — Which provider — AAA, JAMS, NAM, FedArb?
**Default for most consumer apps:** AAA. **For subscription / fintech / mass-arbitration-target apps:** NAM.
**Use in:** § 23.2.

### Q6.4 — Mass-arbitration carve-out?
**Default:** include § 23.6 with expressly-adopted provider rules.

### Q6.5 — 30-day arbitration opt-out?
**Default:** yes (Lyft/Uber/DoorDash model).
**Use in:** § 25.

### Q6.6 — Informal-resolution requirement (notice-then-negotiate)?
**Default:** 30-day notice + 60-day informal-resolution period.
**Use in:** § 22.

### Q6.7 — Governing law and venue?
**Default:** entity's home state (e.g., Delaware) without conflict-of-laws.
**Use in:** § 21, § 23.4.

### Q6.8 — EU/UK consumer carve-out from arbitration?
**Mandatory:** yes — pre-dispute arbitration against EU consumers is generally void.
**Use in:** § 23.3.

---

## Phase 7 — Special triggers

### Q7.1 — Health, fitness, wellness, medical?
**Trigger:** FDA disclosure, no-medical-advice clause, HealthKit terms.
**Use in:** Additional clause in § 18 / § 19; if HealthKit, also § 28.5.

### Q7.2 — Financial — payments, banking, lending, securities?
**Trigger:** GLBA, money-transmitter, securities disclaimers.
**Use in:** Additional clauses.

### Q7.3 — Gambling, contests, sweepstakes?
**Trigger:** State lottery and contest laws; official-rules requirements.
**Use in:** Additional clauses.

### Q7.4 — Children's app or directed to children?
**Trigger:** COPPA + Apple Kids Category + UK Children's Code + GDPR Art. 8.
**Use in:** § 3.1 (age), § 5 (acceptable use), cross-ref to children-targeted privacy policy.

### Q7.5 — User-to-user messaging or comms recording?
**Trigger:** Federal Wiretap + state two-party consent laws (CA, FL, IL, MA, MD, MT, NV, NH, PA, WA).
**Use in:** § 5 (acceptable use of messaging); disclose recording.

### Q7.6 — Marketing email, SMS, push notifications?
**Trigger:** CAN-SPAM (email), TCPA (SMS); statutory $500–$1,500/text damages.
**Use in:** § 7 (subscription marketing), § 14 (privacy cross-ref).

### Q7.7 — Open-source components?
**Use in:** § 12.2 (open-source notice + license URL).

### Q7.8 — API / developer-platform / SDK?
**Trigger:** Separate API terms; attribution; rate limits; commercial-use restrictions.
**Use in:** Additional sub-clauses.

### Q7.9 — Cryptocurrency / web3?
**Trigger:** Howey securities test; state money-transmitter; risk disclosures.
**Use in:** Additional clauses.

### Q7.10 — Adult content / 18+?
**Trigger:** State age-verification laws (TX, UT, LA, AR, MS).
**Use in:** § 3.1 + age verification disclosure.

---

## Phase 8 — Practical / operational

### Q8.1 — Have you decided on the cancellation flow you'll implement?
**Why:** The ToS must match the actual flow. If the user hasn't built it yet, flag it as a CHECKLIST item.

### Q8.2 — Have you registered a DMCA designated agent (if UGC)?
**Why:** Required for § 512 safe harbor. CHECKLIST item if not.

### Q8.3 — Do you have a process for handling EU DSA notices (if UGC + EU)?
**Why:** DSA Art. 16 requires the mechanism. CHECKLIST item.

### Q8.4 — Do you keep records of users' acceptance of the terms?
**Why:** This is **the most-litigated element** of arbitration enforceability. CHECKLIST item: timestamp, IP, version of terms.

### Q8.5 — Do you have a process for material-changes notice?
**Why:** § 26 requires 30 days. CHECKLIST item: email-list mechanism, in-product banner.

### Q8.6 — Any specific language the user wants?
**Why:** Sometimes counsel has drafted boilerplate.

### Q8.7 — Anything we've missed?
**Why:** Always end with a catch-all.

---

## How to ask without being annoying

The interview should feel like a conversation, not a deposition. Group related questions. Use defaults to reduce friction:

- *"I see you have a `PRIVACY.md` for Pacelane LLC's PaceMaker app — I'll match the entity and contact info. Now I need to ask about your subscription model and a few dispute-resolution choices."*
- *"Most consumer subscription apps use AAA arbitration with a 30-day opt-out and the mass-arbitration carve-out — that's what I'll default to unless you want something else."*
- *"Want me to assume worldwide users with EU/UK/Quebec consumer carve-outs from arbitration, or are you US-only?"*

If the user gives a vague answer, gently probe:

- User: *"Just a basic ToS."*
- You: *"Got it. For 'basic', I'll cover the standard 28 sections (Apple EULA minimum, subscription disclosures, arbitration with EU carve-out, etc.) — but I want to confirm one thing: do you handle any user-uploaded content? Even just chat messages or profile photos? That changes what I include for DMCA and DSA."*
