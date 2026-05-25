# Interview question bank

The full question bank for the privacy-policy-generator interview. Use the SKILL.md phase outline as the spine; pull questions from here when you need depth. Don't ask every question — adapt to what the user has already told you and skip the ones that don't apply.

Each question is paired with **why we ask** (in case the user pushes back), the **legal trigger** (which regime requires the answer), and **what to do with the answer**.

---

## Phase 1 — Entity & contact

### Q1.1 — Legal name of the entity publishing the app
**Why:** This is the data controller / business of record. It must be a real legal person.
**Triggers:** GDPR Art. 13(1)(a); CCPA § 1798.130; every state law.
**Use in:** Master template § 2.

### Q1.2 — Entity type and country of registration
**Why:** Determines what laws apply by default and what postal address conventions to use.
**Triggers:** CCPA scope (applies to "businesses" — different test); GDPR scope (EU establishment vs Art. 3(2) extraterritorial); state law thresholds.
**Use in:** Master template § 2; jurisdiction selection.

### Q1.3 — Product name (as users see it)
**Why:** Identifies the Service in the policy.
**Use in:** Throughout.

### Q1.4 — Primary contact email for privacy requests
**Why:** Required by every privacy law. Must be monitored.
**Triggers:** GDPR Art. 13(1)(a); CCPA § 1798.130(a)(1).
**Use in:** Master template § 28.

### Q1.5 — Postal address for privacy requests
**Why:** CCPA technically allows email-only for online-only businesses, but a postal address is best practice and required if you do significant offline business.
**Use in:** Master template § 2, § 28.

### Q1.6 — Do you have an EU/UK representative?
**Why:** GDPR Art. 27 requires one if you offer goods/services to EU/UK users and are not established there. Many small businesses skip this — flag the gap.
**Use in:** Master template § 2; flag in post-flight if missing.

### Q1.7 — Do you have a Data Protection Officer?
**Why:** GDPR Art. 37 requires one only in narrow cases. Don't invent one.
**Use in:** Master template § 2.

### Q1.8 — Where will the policy be hosted?
**Why:** App Store + Play Store require a public HTTPS URL.
**Use in:** Post-flight checklist.

---

## Phase 2 — Users

### Q2.1 — Where do users live?
**Why:** Determines which jurisdictional sections to include. Default to worldwide.
**Use in:** Section selection.

### Q2.2 — Is the app directed to children under 13?
**Why:** Triggers COPPA + Apple Kids Category + multiple state child laws.
**Use in:** Children's-privacy section + interview Phase 6.

### Q2.3 — Is the app "likely to be accessed by" children under 13?
**Why:** Even if not directed, mixed-audience COPPA rules apply if you have actual knowledge or "likely to be accessed by" test.
**Use in:** Same.

### Q2.4 — Is the app "likely to be accessed by" children under 18?
**Why:** UK Children's Code + CA AADC (partially in force) apply.
**Use in:** Same.

### Q2.5 — Do users have accounts?
**Why:** Determines whether the in-app account-deletion clause is required (Apple Guideline 5.1.1(v)).
**Use in:** Master template § 18.

### Q2.6 — Auth methods (email/password, Sign in with Apple, Google, Facebook, magic link, etc.)?
**Why:** Each auth provider is a third party with disclosure obligations.
**Use in:** Master template § 3.2, § 8.

### Q2.7 — B2B or B2C?
**Why:** B2B has controller/processor language; B2C has consumer-rights language.
**Use in:** Throughout.

---

## Phase 3 — Data collected

### Q3.1 — What account info do users provide?
Examples: name, email, phone, profile photo, bio, date of birth, country.
**Use in:** Master template § 3.1.

### Q3.2 — Do users provide payment info?
- Subscription billed through Apple/Google (in-app purchase)?
- Stripe / PayPal / other web checkout?
- Bank account details (ACH)?
**Triggers:** GLBA if financial institution; PCI DSS; CCPA financial-info disclosures.
**Use in:** Master template § 3.3, § 8 (Stripe/etc disclosure).

### Q3.3 — Do users create content?
- Text (notes, posts, journal entries, messages)
- Photos / videos
- Audio recordings
- Files / documents
- Gameplay state
**Use in:** Master template § 3.4.

### Q3.4 — Do users message each other or contact support?
**Use in:** Master template § 3.5.

### Q3.5 — Does the app collect location?
- Foreground only / background?
- Precise / approximate?
- What feature uses it?
- Stored or just used in memory?
**Triggers:** CCPA SPI (precise location); state laws; Washington MHMDA (if near healthcare).
**Use in:** Master template § 3.6.

### Q3.6 — Does the app use HealthKit / Apple Health / Health Connect?
- Which data types read?
- Which data types written?
- Stored on server or device only?
**Triggers:** Apple Guideline 5.1.3; HIPAA (if covered entity); MHMDA; GDPR Art. 9; state health laws.
**Use in:** Master template § 3.7; flag if uses Health for ads (forbidden).

### Q3.7 — Does the app collect biometric data beyond on-device Face ID?
- Voice prints?
- Face matching (Persona / Onfido)?
- Fingerprint stored off-device?
**Triggers:** Illinois BIPA; Texas CUBI; Washington biometric law; GDPR Art. 9.
**Use in:** Master template § 3.8.

### Q3.8 — Does the app access contacts, calendar, reminders?
**Use in:** Master template § 3.9.

### Q3.9 — Does the app use camera, microphone, photos?
- When/why?
- Stored or transmitted?
**Use in:** Master template § 3.10.

### Q3.10 — Device identifiers
- IDFA (iOS) — uses ATT?
- IDFV — yes by default
- AAID (Android)?
- Internal pseudo-anonymous user IDs?
**Triggers:** ATT; AAID disclosure; GDPR persistent identifier rules.
**Use in:** Master template § 3.11.

### Q3.11 — What usage / event data is logged?
- Which screens, taps, sessions?
- Custom events for product analytics?
**Use in:** Master template § 3.12.

### Q3.12 — Are inferences or predictions generated?
- Recommendation models?
- Churn risk?
- Ad-interest profiles?
**Triggers:** CCPA inferences as PI; GDPR profiling; state profiling opt-out.
**Use in:** Master template § 3.14.

### Q3.13 — Any AI / LLM features that send prompts to a third party?
- OpenAI / Anthropic / Google / Mistral?
- Are prompts retained? For how long? Used for training?
- Are voice or image inputs sent?
**Use in:** Master template § 3.16; ai/llm disclosure paragraph.

### Q3.14 — Special category data?
- Race, ethnicity, religion, politics, union membership, sexual orientation, sex life
- Genetic, biometric, health
- Immigration status
**Triggers:** GDPR Art. 9 explicit consent; CCPA SPI; multiple state laws.
**Use in:** Master template § 3.15; flag for lawyer review.

---

## Phase 4 — Third parties

### Q4.1 — Analytics providers
Common: Firebase Analytics, Mixpanel, Amplitude, PostHog, Segment, Heap, Adobe Analytics, Google Analytics.
**Use in:** Master template § 8.

### Q4.2 — Crash reporting / observability
Common: Crashlytics, Sentry, Bugsnag, Datadog, New Relic, Instabug, Rollbar.

### Q4.3 — Attribution / MMP
Common: AppsFlyer, Adjust, Branch, Kochava, Singular, Tenjin.
**Triggers:** Usually counts as "share" under CCPA.

### Q4.4 — Advertising
Common: AdMob, Meta Audience Network, AppLovin MAX, Unity Ads, ironSource, Mintegral, Vungle, Chartboost, TikTok Pangle.
**Triggers:** ATT prompt required if uses IDFA; CCPA "sale/share".

### Q4.5 — Push / engagement
Common: FCM, OneSignal, Iterable, Braze, CleverTap, Airship, Customer.io, MoEngage.

### Q4.6 — Subscriptions / IAP
Common: RevenueCat, Adapty, Qonversion, Superwall, Apphud.

### Q4.7 — Auth (beyond app-native)
Common: Auth0, Clerk, Stytch, Firebase Auth, Supabase Auth.

### Q4.8 — Backend / BaaS
Common: Firebase, Supabase, AWS Amplify, Parse, Hasura.

### Q4.9 — Hosting / cloud provider
Common: AWS, GCP, Azure, Vercel, Cloudflare, Fly.io, Netlify.
**Use in:** Disclose as sub-processor.

### Q4.10 — Support
Common: Intercom, Zendesk, Helpshift, Crisp, Sendbird.

### Q4.11 — Payments (beyond app store IAP)
Common: Stripe, PayPal, Square.

### Q4.12 — Maps
Common: Google Maps SDK, Mapbox.

### Q4.13 — Email/SMS
Common: SendGrid, Postmark, Mailgun, Resend, Twilio.

### Q4.14 — A/B test / feature flags
Common: LaunchDarkly, Statsig, Optimizely, Split.io, GrowthBook, Firebase Remote Config.

### Q4.15 — KYC / identity verification
Common: Persona, Onfido, Stripe Identity, Plaid Identity.
**Triggers:** Heavy biometric disclosure.

### Q4.16 — Financial integration
Common: Plaid, Yodlee, MX, Finicity.
**Triggers:** GLBA implications.

### Q4.17 — AI / LLM (already covered in Q3.13)

### Q4.18 — Anything else
Catch-all: anything that touches user data must be disclosed.

---

## Phase 5 — Sharing & purposes

### Q5.1 — What are the high-level purposes?
Map to canonical purpose taxonomy in `canonical-structure.md`.

### Q5.2 — Do you sell or share data for advertising?
**Why:** Determines whether CCPA opt-out is required and whether "Do Not Sell or Share My Personal Information" link is mandatory.
**Triggers:** CCPA § 1798.135.

### Q5.3 — Do you share user-generated content with other users (publishing)?
**Why:** Disclose what is public vs private.

### Q5.4 — Do you share data with affiliates, parent/subsidiary companies?
**Use in:** Sharing section.

### Q5.5 — Have you ever transferred data due to merger/acquisition?
**Why:** Disclose the possibility.

### Q5.6 — Do you respond to law-enforcement requests?
**Why:** Best to disclose general policy (lawful requests honoured; transparency report if you publish one).

### Q5.7 — Do you use data for training your own ML/AI models?
**Why:** Newly important — disclose.

---

## Phase 6 — Special triggers

### Q6.1 — Healthcare context — HIPAA
- Are you a covered entity?
- Do you sign BAAs with healthcare providers?
- Will you handle PHI?

### Q6.2 — Financial context — GLBA
- Are you a financial institution?
- Are you processing financial data for users?

### Q6.3 — Education context — FERPA / SOPIPA
- Are you contracted with K-12 schools?
- Do you process "education records"?

### Q6.4 — Voice/video recording features
- Two-party consent states require disclosure
- TCPA implications for outbound calls

### Q6.5 — Adult content / age verification
- TX, UT, LA, AR, MS age-verification laws

### Q6.6 — Cryptocurrency / financial assets
- Money-transmitter / FinCEN implications

### Q6.7 — Connected devices / IoT
- Additional disclosure needs

### Q6.8 — Workplace surveillance / employee monitoring
- Different legal regime; CA workplace monitoring law

---

## Phase 7 — Rights mechanisms

### Q7.1 — How do users exercise rights?
- Email-only?
- Web form?
- In-app toggle for opt-outs?
- Authorised agent process?

### Q7.2 — How will you verify identity for requests?
- For authenticated requests (logged-in user): typically email confirmation
- For unauthenticated requests: a defined verification flow

### Q7.3 — How will you handle GPC signals?
- Browser-based recognition?
- Authenticated session opt-out?

### Q7.4 — Appeals process for denied requests?
- Required by most state laws

### Q7.5 — Marketing opt-out flow?
- Email unsubscribe links?
- In-app toggle?

---

## Phase 8 — Practical iOS / Android

### Q8.1 — Will you support Privacy Manifest in iOS?
- Required since May 1, 2024
- Generate from Xcode

### Q8.2 — Have you completed App Privacy Details in App Store Connect?
- Must match the policy

### Q8.3 — Have you completed Data Safety in Play Console?
- Must match the policy

### Q8.4 — Is there an in-app account deletion flow?
- Required by both Apple and Google

### Q8.5 — Web-based account deletion (Google Play requirement)?
- Required since May 31, 2024 for Play

### Q8.6 — ATT prompt copy (if applicable)?
- Must align with policy

---

## Phase 9 — Final pass

### Q9.1 — Have you ever had a privacy incident or breach?
- Disclose breach-response practice
- Don't disclose specific incidents in the policy unless required by law

### Q9.2 — Do you have a security certification (SOC 2, ISO 27001)?
- Reference in security section

### Q9.3 — Any specific language the user wants?
- Sometimes counsel has drafted boilerplate

### Q9.4 — Anything we've missed?
- Always end with a catch-all

---

## How to ask without being annoying

The interview should feel like a conversation, not a deposition. Group related questions. Use defaults to reduce friction:

- *"I see you're using Firebase Analytics, Mixpanel, and AppsFlyer from the project. I'll include all three. Push back if any of those should be removed."*
- *"Most consumer apps default to 30-day retention for diagnostic logs and 90-day rotation for backups. OK to use those, or do you have different policies?"*
- *"You said the app isn't for kids. I'll add a clean disclaimer in the policy along with the COPPA notice in case a child slips through — does that work?"*

If the user gives a vague answer, gently probe:

- User: *"We don't share data with third parties."*
- You: *"Got it — but to double-check: do you use any analytics, crash reporting, ads, attribution, or push notification SDKs? Those are technically third parties for disclosure purposes, even if you don't think of them that way."*
