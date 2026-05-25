# Canonical privacy policy structure

This reference codifies the **canonical section structure** of a modern (2026-era) privacy policy, synthesised from the leading generators and the actual statutory requirements.

Load at Phase 3 (data category mapping) and Phase 7 (generation) of the workflow.

---

## Why this structure

We surveyed iubenda, Termly, TermsFeed, FreePrivacyPolicy, PrivacyPolicies.com, GetTerms, Termageddon, and the App Privacy Policy Generator (open source). The structure below is the union of best practices, ordered to:

1. **Front-load identity and "what we collect"** — the questions users actually want answered
2. **Map every section to a specific legal requirement** so nothing is decorative
3. **Group jurisdictional notices at the end** so they don't interrupt the main read
4. **Make navigation easy** — every major section gets a heading users can link to

The order is opinionated but the inclusion is exhaustive. Drop sections that don't apply, but follow the order for the ones that remain — readers and reviewers expect it.

---

## Section list (in order)

| # | Section | Required by |
|---|---|---|
| 1 | About this policy | Best practice |
| 2 | Who we are (controller / business) | GDPR Art. 13(1)(a), CCPA, all state laws |
| 3 | The information we collect | GDPR Art. 13(1)(c), CCPA § 1798.130, state laws |
| 4 | How we collect information | GDPR Art. 14(2)(f), CalOPPA |
| 5 | How we use information (purposes) | GDPR Art. 13(1)(c), CCPA, all state laws |
| 6 | Legal bases for processing | GDPR Art. 13(1)(c)+(d) |
| 7 | How we share information | GDPR Art. 13(1)(e), CCPA § 1798.130, state laws |
| 8 | Third-party services and SDKs | App Store Guideline 5.1.1, CalOPPA, all state laws |
| 9 | Advertising and analytics | ATT, ePrivacy, CCPA "sale/share" |
| 10 | International data transfers | GDPR Arts. 44-49, UK IDTA, China PIPL, LGPD Arts. 33-36 |
| 11 | How long we keep information | GDPR Art. 13(2)(a), CCPA § 1798.100(a)(3), COPPA |
| 12 | Information security | GDPR Art. 32 implicit, GLBA, state breach laws |
| 13 | Your rights and choices | GDPR Arts. 15-22, CCPA, all state laws, LGPD, PIPEDA |
| 14 | Children's privacy | COPPA, GDPR Art. 8, all state child rules |
| 15 | Automated decision-making and profiling | GDPR Art. 22, CO/CT/MN profiling opt-out |
| 16 | Cookies and similar technologies | ePrivacy, CalOPPA |
| 17 | Push notifications and in-app messages | App Store Guidelines, FTC enforcement |
| 18 | Account creation and deletion | Apple Guideline 5.1.1(v), GDPR Art. 17 |
| 19 | Notice to California residents (CCPA/CPRA + CalOPPA + Shine the Light) | CCPA/CPRA |
| 20 | Notice to other US state residents | VA, CO, CT, UT, TX, OR, MT, IA, TN, IN, KY, RI, MD, NJ, NH, DE, NE, MN, FL |
| 21 | Notice to EEA, UK, and Swiss residents | GDPR, UK GDPR, revFADP |
| 22 | Notice to Brazilian residents | LGPD |
| 23 | Notice to Canadian residents | PIPEDA + Quebec Law 25 |
| 24 | Notice to Australian residents | Privacy Act / APPs |
| 25 | Notice to other jurisdictions | NZ, JP, KR, CN, IN, ZA, AE, SA |
| 26 | Do Not Track and Global Privacy Control | CalOPPA, CCPA/CPRA + state UOOM mandates |
| 27 | Changes to this policy | CalOPPA, best practice |
| 28 | How to contact us | GDPR Art. 13(1)(a), CCPA § 1798.130, all |
| 29 | Legal disclaimer | Our own protection |

---

## Data-category spine

When walking through "the information we collect", use this spine (which is a superset of Apple's App Privacy Details taxonomy, with categories that don't fit Apple's buckets added at the end):

### Identifying info
- Real name
- Pseudonym / username / display name
- Email address
- Phone number
- Physical / postal address
- Date of birth, age, age range
- Government-issued identifiers (SSN, driver's license, state ID, passport, tax ID, immigration status)
- Account/profile photo

### Authentication
- Password (always disclose if stored, even if hashed)
- Auth tokens (third-party login IDs, social account IDs)
- Biometric authentication (Face ID, Touch ID — on-device only)

### Financial / payment
- Payment card details (or token if Stripe-style)
- Bank account details
- Subscription tier and status
- Purchase history
- Billing address
- Tax ID / VAT number

### Content
- User-generated text (posts, notes, journal entries, messages)
- Photos and videos
- Audio recordings
- Documents and files
- Gameplay content / saved games

### Communications
- Email content (if email is a feature)
- Chat / DM content
- Customer support correspondence
- Call/video recordings (with two-party consent considerations)

### Location
- Precise location (GPS, <100m accuracy)
- Coarse location (city/region)
- IP-derived location
- Foreground vs background
- Geofences

### Device & technical
- Device model
- OS and version
- App version
- Locale, language, time zone
- IDFA (iOS, ATT-gated)
- IDFV (iOS)
- AAID (Android)
- Internal user ID (your own)
- Cookies, local storage (web)
- Push tokens
- Screen size, available storage, battery (if accessed)

### Network
- IP address
- ISP
- Mobile carrier
- Connection type (cell / wifi)

### Diagnostics
- Crash logs (which may contain user content fragments)
- Performance metrics
- Error reports
- Anonymous usage telemetry

### Usage
- Feature interactions / button taps
- Screen views
- Session duration / frequency
- Events
- Time of day / day of week patterns
- Referrer / install source

### Health / fitness
- Workouts
- Heart rate
- Sleep
- Nutrition logs
- Mood / mental health entries
- Symptoms / medications
- Clinical health records
- HealthKit data (each type granular)
- Reproductive health
- Gender-affirming care info

### Biometric
- Voice prints
- Face prints / facial templates
- Fingerprints
- Iris/retina scans
- Gait / behavioural biometrics

### Sensitive / special category
- Race or ethnicity
- Religious or philosophical beliefs
- Political views
- Trade union membership
- Sexual orientation
- Sex life
- Genetic data
- Health data
- Immigration / citizenship status

### Contacts / address book
- Names, emails, phone numbers from contacts list

### Calendar / reminders
- Event titles, dates, locations
- Attendees

### Camera / photos / mic
- Camera capture
- Audio capture
- Photo library reads

### Inferences
- Preferences derived from behaviour
- Predictions (e.g., LTV, churn risk, ad interest)
- Profiles built from multiple sources

### Inputs to AI/LLM features
- Prompts
- File uploads to AI
- Voice recordings to AI

### Children's data
- Any of the above, when collected from a child

---

## Purpose taxonomy

When mapping "why" we collect each category, use these purposes (which align with CCPA, GDPR, and App Privacy Details):

1. **Provide the service** — core functionality (sync, accounts, sessions)
2. **Process transactions** — purchases, refunds, subscriptions, chargebacks
3. **Customer support** — respond, troubleshoot, resolve disputes
4. **Improve the service** — analytics, A/B testing, debugging
5. **Personalise** — recommendations, content selection, onboarding flow
6. **Security and fraud prevention** — anomaly detection, abuse handling
7. **Communicate with you** — service notices, security alerts, marketing (with consent)
8. **Advertising and measurement** — first-party ads, third-party ads, attribution
9. **Research and development** — new features, future products
10. **Compliance with law** — respond to lawful requests, defend claims
11. **Protect vital interests** — safety, life-or-death scenarios
12. **Other** — anything else, explicitly described

---

## Sharing categories

When mapping "who we share with", use these categories:

1. **Service providers / processors** — bound by contract to use data only on our instructions
2. **Other users** — when the user directs us to (e.g., shared content)
3. **Independent third parties** — for their own purposes; this is often "sale" or "share" under CCPA
4. **Acquirers** — in corporate transactions (merger, acquisition, asset sale, bankruptcy)
5. **Legal authorities** — in response to lawful requests, court orders, subpoenas
6. **Professional advisors** — lawyers, accountants, consultants, under confidentiality
7. **Affiliates** — parent, subsidiary, sister companies
8. **Aggregated / de-identified** — recipients of non-personal data derived from your data

---

## Rights taxonomy

For each rights section, normalise to:

1. **Access** — get a copy of the data
2. **Rectification / correction** — fix inaccuracies
3. **Erasure / deletion** — have the data deleted
4. **Restriction** — limit further processing
5. **Portability** — receive in machine-readable format
6. **Objection** — object to processing based on legitimate interests
7. **Withdraw consent** — for consent-based processing
8. **Opt-out of sale / share** — CCPA + state laws
9. **Limit use of sensitive PI** — CCPA
10. **Opt-out of targeted advertising** — state laws
11. **Opt-out of profiling with significant effects** — GDPR Art. 22, state laws
12. **Appeal a denial** — state laws
13. **Complain to a supervisory authority** — GDPR + most laws

---

## What goes ABOVE vs BELOW the fold

**Above the fold** (visible without scrolling):
- Last updated / effective date
- The "At a glance" table (optional but recommended)
- Contact email

**In the main body** (the bulk):
- Sections 1-18

**Below the fold** (regional / specialty appendices):
- Sections 19-25 (regional notices)
- Sections 26-29 (DNT, changes, contact, disclaimer)

This matches reader behaviour: people skim for "what do you do with my data" and "how do I delete my account", then jump to the regional section if they're in a particular jurisdiction.

---

## What to include vs link out

**Include in full:**
- Data categories and purposes (every regulator wants this)
- Rights and how to exercise them
- Retention periods
- Sharing recipients (by category and, where the law requires, by name)

**Link out:**
- Each third party's own privacy policy
- The relevant supervisory authority for complaints
- Industry opt-out networks (DAA, EDAA, AppChoices)
- Apple/Google's own platform policies

**Do NOT link out for:**
- Your own data subject request flow (must be in your own product)
- Statutory citations (cite them inline so the user can verify)

---

## Modern features to consider including

- **Privacy summary / TL;DR** at the top — readability boost (FTC has called for these)
- **Layered privacy notice** — short version + link to full version
- **Effective date + "Previous versions" link** — transparency about changes
- **Privacy choices dashboard** — interactive opt-out toggles in-product
- **Just-in-time disclosures** — show a mini-disclosure right when a sensitive permission is requested (in addition to Info.plist string)
- **Data subject request portal** — form-based intake instead of email
- **Print-friendly version** — for users who want to save / print
- **Translated versions** — for non-English markets (India, France, Germany, Brazil, Japan, Korea, China)

---

## What every modern policy should AVOID

- "We may share your information with third parties" — too vague; itemise
- "We collect information you provide" — too vague; list categories
- "We use cookies to improve your experience" — too generic; identify each cookie/SDK
- "We comply with applicable law" — meaningless; identify the specific laws
- "By using our service, you consent to this policy" — implied consent doesn't satisfy GDPR
- "We may update this policy at any time" — say *how* you notify users
- "We retain data as long as necessary" — give actual retention periods or criteria
- Boilerplate "we sell no data" if you have any ad SDK — almost always wrong under CCPA

---

## Versioning convention

Use ISO date for the effective date. Maintain a CHANGELOG within the policy or as a separate document, accessible from the policy:

```
## Previous versions

| Effective | Summary of changes |
|---|---|
| 2026-05-24 | Initial publication |
| 2026-06-15 | Added Mixpanel disclosure following SDK integration |
| 2026-08-01 | Added India DPDPA section ahead of compliance deadline |
```
