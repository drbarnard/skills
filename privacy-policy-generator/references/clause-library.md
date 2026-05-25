# Clause library

Drop-in, regulator-tested clause language organised by topic. Use these as building blocks when generating a privacy policy — adapt the bracketed placeholders to the user's specifics, never copy verbatim if a fact differs.

Load this reference at Phase 7 (generation) when you need exact language for a particular clause.

---

## B2B controller/processor framing (when end-user accesses through their employer)

Up-front placement (after the introduction, before "Information we collect"):

```
**An important distinction.** For most of the information you submit through
[PRODUCT_NAME] — the documents you create, the comments and edits you make, and
the user-account information your organisation provisioned for you — your
**organisation is the controller** of that information and [ENTITY_NAME] is the
**processor**, acting on the organisation's documented instructions under a Data
Processing Addendum (DPA). For information we collect for our own purposes
(operational analytics, billing, security, fraud prevention, and the operation
of our marketing site), [ENTITY_NAME] is the controller. We explain this
distinction throughout the policy.

If you are an end user (an "Authorised User") and you want to exercise a right
over data your organisation controls (for example, to delete a document or
correct your profile), please **contact your organisation's administrator first**.
We will support reasonable requests we receive directly, but the organisation's
instructions take precedence under the DPA.
```

DPA on request (in the "Who we are" section):

```
### Data Processing Addendum (DPA)

If you are a Customer and require a Data Processing Addendum under GDPR
Article 28 (or its UK, Swiss, or other equivalents), please email
[PRIVACY_CONTACT_EMAIL]. Our DPA includes Standard Contractual Clauses, a
sub-processor list, and our security and audit commitments.
```

---

## Identity & contact

```
The controller of your personal information (or, for our California users, the
"business") is [ENTITY_LEGAL_NAME], a [ENTITY_TYPE — e.g., Delaware corporation /
California LLC / sole proprietorship registered in [STATE/COUNTRY]] with its
principal place of business at [ENTITY_ADDRESS].

For any privacy question, please contact:
- Email: [PRIVACY_CONTACT_EMAIL]
- Postal mail: [ENTITY_NAME], Attn: Privacy, [ADDRESS]
```

EU representative (Art. 27 GDPR):

```
Our EU representative, designated pursuant to Article 27 of the GDPR, is:
[EU_REP_NAME], [EU_REP_ADDRESS], [EU_REP_EMAIL].
```

DPO:

```
We have appointed a Data Protection Officer who can be reached at [DPO_EMAIL].
```

---

## Data collection — opening framing

```
We collect information about you in three ways:

1. **Information you give us** — when you register, fill in fields, create content,
   subscribe, contact support, or otherwise provide information directly.

2. **Information collected automatically** — when you use [PRODUCT_NAME], we and
   our service providers automatically collect information about your device,
   your network, and your interactions with the Service.

3. **Information from third parties** — when you sign in with a third-party
   identity provider, when the app stores deliver a purchase confirmation, or
   when our partners share information with us about [SPECIFIC_PARTNER_DATA].
```

---

## Account & contact info

```
When you create an account, we collect [LIST — e.g., "your email address, a
password (stored only as a salted hash), your display name, and any optional
profile fields you choose to fill in"]. {{If applicable: "If you sign in with
[Apple / Google / Facebook], we receive your unique account identifier,
verified email address, and basic profile information instead of a password."}}
```

---

## Payment info (Stripe / Apple / Google)

```
Payments are processed by [Stripe / Apple / Google / [OTHER]]. We do not receive
or store your full payment card number. We receive only [TOKENS_DESCRIPTION —
e.g., "a payment-method token, the last four digits of your card, the card's
brand and expiration, and the country of your billing address"], along with the
transaction outcome (success / failure / refund) and the subscription state.
```

---

## Location

Foreground only:
```
With your permission, we access your location while [USE_CASE — e.g., "you are
actively using the Service"] in order to [PURPOSE — e.g., "show you content
relevant to your area"]. We use the precision level you have granted to your
device — [PRECISE / APPROXIMATE]. You can change or revoke this permission at
any time in your device settings.
```

Background:
```
This Service uses background location to [PURPOSE — e.g., "trigger geofenced
reminders" / "calibrate workouts even when the app is closed"]. Background
location access is requested separately from foreground access on both iOS and
Android. We do not use background location for advertising or to build a
profile of your movements. You can revoke this permission at any time in
[iOS: Settings → Privacy & Security → Location Services → [APP_NAME] /
Android: Settings → Apps → [APP_NAME] → Permissions].
```

---

## Health (HealthKit / Health Connect)

```
With your explicit permission, we read [DATA_TYPES — e.g., "step count, workouts,
heart rate, and sleep analysis"] from [Apple Health / Health Connect] and write
back [DATA_TYPES — e.g., "any workouts you complete inside [APP_NAME]"].

We use Health data only to [PURPOSE — e.g., "personalise your training plan"
/ "show you trends over time"]. We never use Health data for advertising or
marketing, and we never share Health data with third parties for their own
purposes. We process Health data on-device wherever possible. {{If applicable:
"If you choose to enable cloud sync, your Health data is encrypted in transit
(TLS 1.2+) and at rest on our servers."}}

You can revoke our access at any time in [iOS: Settings → Health → Data Access
& Devices → [APP_NAME] / Android: Health Connect → Manage data → [APP_NAME]].
Revoking access does not delete previously synced data — to delete it, please
also use the deletion flow at [PATH].
```

---

## Biometric (Illinois BIPA compliant)

```
[FEATURE_NAME] uses biometric data — specifically [DATA — e.g., "a faceprint
derived from a photo you submit"] — to [PURPOSE — e.g., "verify your identity
before account recovery"].

We retain biometric data for [PERIOD — e.g., "no longer than 30 days after the
purpose has been satisfied, and in no event longer than one year"]. We store
biometric data with industry-standard encryption (TLS 1.2+ in transit, AES-256
at rest) and access controls at least equal to those we use for our other
confidential information.

We do not sell, lease, trade, or otherwise profit from biometric data, and we
disclose it only [LIST — e.g., "to our biometric verification provider,
[PROVIDER_NAME], acting as our processor under written contract"].

By using [FEATURE_NAME], you provide written release for the collection,
storage, and use of biometric data for the purpose stated above. You may
withdraw this release at any time by contacting [PRIVACY_CONTACT_EMAIL]; we
will delete your biometric data within [TIMEFRAME].
```

---

## Children (not directed to children — most common case)

```
[PRODUCT_NAME] is not directed to children under 13, and we do not knowingly
collect personal information from children under that age. If you are under 13,
please do not use the Service. If you are a parent or guardian and believe we
have collected personal information from your child, please contact us at
[PRIVACY_CONTACT_EMAIL] and we will delete the information promptly.

For California residents under 16: we do not sell or share your personal
information unless you (if you are 13–15) or your parent or guardian (if you
are under 13) has provided affirmative authorisation.
```

---

## Cookies (web companion)

Minimal cookie clause:
```
Our website uses cookies and similar technologies (such as pixel tags and local
storage) to operate the site, remember your preferences, measure performance,
and (with your consent where required by law) personalise content and
advertising.

You can manage cookies via our cookie banner the first time you visit, and via
the **Cookie Settings** link in our footer at any time. You can also manage
cookies in your browser settings. Disabling cookies may affect the
functionality of the site.

Categories of cookies we use:

- **Strictly necessary** — required for the site to function (session,
  authentication, load balancing). Always active.
- **Functional** — remember your preferences (language, region). Set with your
  consent.
- **Analytics** — understand how visitors use the site (Google Analytics,
  Plausible, [OTHER]). Set with your consent.
- **Advertising** — personalise and measure advertising ([PROVIDERS]). Set with
  your consent.
```

---

## International transfers (post-Schrems II)

```
We are based in [ENTITY_COUNTRY] and operate the Service from [PRIMARY_REGION].
Your information may be stored and processed in any country where we or our
service providers maintain facilities, including the United States.

When we transfer personal information from the EEA, UK, or Switzerland to a
country that has not been recognised by the European Commission (or the UK or
Swiss authorities) as providing an adequate level of protection, we rely on
appropriate safeguards including:

- **Standard Contractual Clauses** (the EU SCCs of June 4, 2021; the UK
  International Data Transfer Addendum; the Swiss-specific addendum)
- **The EU-US Data Privacy Framework** (and the UK and Swiss extensions) for
  certified US recipients
- **Your explicit consent**, where applicable
- **Necessity for the performance of our contract with you** (GDPR Art. 49(1)(b))

You can request a copy of the safeguards we use for a particular transfer by
contacting us at [PRIVACY_CONTACT_EMAIL].
```

---

## Retention (with table)

```
We retain personal information only as long as necessary to fulfil the purposes
described in this policy, unless a longer period is required or permitted by
law.

| Category | Retention |
|---|---|
| Account information | While your account is active, then deleted within 30 days of deletion |
| Subscription and transaction records | 7 years to comply with tax and accounting requirements |
| User-generated content | Until you delete it or delete your account |
| Diagnostic and crash logs | Up to 90 days |
| Support correspondence | Up to 3 years for service quality and dispute resolution |
| Backups | Backups are rotated within 90 days |
| Marketing preferences | Until you unsubscribe |
| Records of consent and consent withdrawals | 6 years (for compliance evidence) |

When we no longer need information, we delete or anonymise it. Anonymised
information that can no longer be linked to you may be retained for analytical
purposes indefinitely.
```

---

## Account deletion

```
You can delete your account from within the app at any time:
**[Settings → Account → Delete Account]**. You can also email
[PRIVACY_CONTACT_EMAIL] with the subject line "Delete my account" to request
deletion.

When you delete your account:
- Your account record is deactivated immediately and made inaccessible to you
- Your personal information is deleted from our production systems within 30
  days
- Backups containing your data are overwritten within 90 days
- Some information may be retained longer where required by law (e.g.,
  transaction records for tax purposes), where necessary for security or fraud
  prevention, or in fully anonymised form for analytics
```

---

## No-accounts pattern (for apps without user registration)

Use this template when the app does not require users to register, log in, or create an account, and the only identifiers tying data to a person are device-level (analytics device IDs, subscription user IDs, App Store transaction IDs, etc.).

### Disclosure framing in the rights section

```
**How we verify requests.** Because [APP_NAME] does not require accounts,
we cannot verify your identity through a username and password. To verify
a request, we may ask you to provide [IDENTIFIER_1, e.g., "your Amplitude
device identifier"] or, if applicable, [IDENTIFIER_2, e.g., "your App
Store transaction identifier for a recent purchase"]. We will only
respond to requests we can reasonably verify.
```

### Deletion framing

```
Most data is stored only on your device. Deleting the app removes most
personal data immediately. For data held by our service providers
([PROCESSOR_LIST]), contact us at [PRIVACY_EMAIL] and we will coordinate
with the relevant provider on your behalf, using the verification
procedure above.
```

### What CAN'T be verified

```
If we cannot reasonably verify that you are the person whose data you are
asking us to access, correct, or delete, we may deny the request. This
typically happens when a requester cannot provide a device identifier
we can use to locate their data. If your request is denied for this
reason, you may [APPEAL_PROCEDURE, e.g., "appeal by replying to our
response email"], or you may delete the [APP_NAME] app from your device
— which immediately removes the local copy of your data — and contact
our service providers directly to request deletion of any anonymous
records they hold.
```

### Engineering follow-up (NOT a policy clause — a required app affordance)

If the above clauses promise the user they can provide IDs such as analytics device identifiers, subscription user IDs, or App Store transaction IDs for verification, the app must actually expose those IDs somewhere copyable. A privacy policy that promises verification through device IDs but provides no way for users to discover those IDs is a misleading disclosure.

The canonical pattern for any app using the no-accounts template:

- A Settings → About → Diagnostics (or similar) screen with one row per identifier the policy references, each labeled in plain language (e.g., "Anonymous device ID", "App Store user ID").
- A copy-to-clipboard action on each row.
- A short explainer above the rows: *"If you need to make a privacy request (access, correction, or deletion), share these IDs with us so we can verify and locate your data."*

Track the affordance as a launch blocker for any app using this template. The specific SDK calls vary by stack (analytics SDK, subscription SDK, auth library, etc.) — pull the right call from each vendor's documentation for the IDs the policy actually mentions.

---

## Marketing / consent withdrawal

```
We send transactional emails (e.g., account confirmations, password resets,
security alerts, subscription notifications) regardless of your marketing
preferences, because we need to send them to provide the Service.

We send marketing emails only if you have opted in. You can unsubscribe at any
time:
- Click "Unsubscribe" at the bottom of any marketing email
- Email [PRIVACY_CONTACT_EMAIL] with the subject "Unsubscribe"
- Toggle marketing off in [Settings → Notifications]
```

---

## Push notifications

```
With your permission, we send push notifications for [PURPOSES — e.g., "service
updates, reminders you have scheduled, and replies to your activity"]. You can
disable push notifications at any time:
- iOS: Settings → Notifications → [APP_NAME]
- Android: Settings → Apps → [APP_NAME] → Notifications

To deliver push notifications, we use [PROVIDER — e.g., "Firebase Cloud
Messaging on Android and Apple Push Notification service on iOS"]. The push
provider receives a per-installation push token and the contents of each
notification we send.
```

---

## Security

```
We use industry-standard administrative, technical, and physical safeguards to
protect personal information against unauthorised access, alteration,
disclosure, or destruction. These include:

- **Encryption in transit** using TLS 1.2 or higher
- **Encryption at rest** for sensitive data
- **Access controls and authentication** on our internal systems, with the
  principle of least privilege
- **Logging and monitoring** of access to user data
- **Regular review** of our security posture
{{If applicable: "- **SOC 2 Type II / ISO 27001 / [OTHER_AUDIT]** certification"}}

No system is perfectly secure. If we ever become aware that your personal
information has been compromised in a way that creates a risk to you, we will
notify you and the relevant regulators as required by law (within 72 hours
under GDPR).
```

---

## Automated decisions / profiling

```
We use the following automated processes that may have a significant effect on
you:

**[PROCESS_NAME]** — [DESCRIPTION — e.g., "automatic suggestion of friends to
follow based on your activity within the app"]. The logic uses [BRIEF_LOGIC].
The likely consequences are [CONSEQUENCES]. A human does not review each
output, but you can [CONTEST_METHOD — e.g., "dismiss any suggestion, request
human review by emailing [CONTACT]"].

You have the right not to be subject to a decision based solely on automated
processing — including profiling — that produces legal effects concerning you
or similarly significantly affects you. To exercise this right, contact
[PRIVACY_CONTACT_EMAIL].
```

---

## AI / LLM as a product feature (no significant effects)

Use this template when your app uses a third-party LLM (Anthropic, OpenAI, Google, Mistral, etc.) to generate output the user sees — coaching messages, summaries, translations, suggestions, generated images — but the AI does NOT make decisions with legal or significant effects. For significant-effects AI, use the "Automated decisions / profiling" section above instead.

### Standard disclosure (direct API access)

```
**[FEATURE_NAME] uses AI.** When you [TRIGGER], we send the following to
[LLM_PROVIDER]:

- [DATA_FIELD_1]
- [DATA_FIELD_2]

[LLM_PROVIDER]'s [MODEL_NAME] processes this data and returns
[OUTPUT_TYPE], which is displayed in the app.

These outputs are informational only. [APP_NAME] does not use AI or
profiling to make any decision about you that produces legal, financial,
employment, credit, insurance, or other significant effects.
```

### Zero Data Retention via aggregator (Cloudflare AI Gateway, AWS Bedrock, etc.)

When you don't have direct ZDR but route through an aggregator that has negotiated ZDR with the provider:

```
Requests reach [LLM_PROVIDER] through [AGGREGATOR, e.g., "Cloudflare's AI
Gateway"], which operates under a Zero Data Retention agreement with
[LLM_PROVIDER], so [LLM_PROVIDER] does not retain prompts or responses
after processing. [AGGREGATOR]'s role is limited to relaying the request
between your device and [LLM_PROVIDER]. [AGGREGATOR] may retain minimal
operational logs (request metadata, IP) per its standard policy.
```

### When ZDR is NOT in place (standard 30-day retention)

Don't claim ZDR you don't have. Anthropic's standard commercial API and OpenAI's API both retain prompts/outputs for up to 30 days for abuse monitoring:

```
Under [LLM_PROVIDER]'s commercial API terms, [LLM_PROVIDER] retains
inputs and outputs for up to 30 days for abuse monitoring and
trust-and-safety review, then deletes them. [LLM_PROVIDER] does not use
this data to train [LLM_PROVIDER]'s models.
```

### One-time vs. continuous processing — opt-out framing

If the AI processing is **continuous** (every interaction triggers it), include a real opt-out:

```
You can disable [FEATURE_NAME] at any time in Settings → [PATH]. When
disabled, no further data is sent to [LLM_PROVIDER].
```

If the AI processing is **one-time** (triggered once per user, e.g., during onboarding), do NOT promise an opt-out you can't deliver after the fact. Frame it accurately:

```
[FEATURE_NAME] runs once per user during [PHASE]. Once it has run, no
further data is sent to [LLM_PROVIDER] from your device.
```

---

## CCPA "Do Not Sell or Share" page intro

```
Do Not Sell or Share My Personal Information

This page lets California residents opt out of the "sale" or "sharing" of
their personal information as defined in the California Consumer Privacy Act
(as amended by the California Privacy Rights Act).

[Toggle: "Opt out of sale and sharing" — ON/OFF]
[Toggle: "Limit use of sensitive personal information" — ON/OFF]

We also honour the Global Privacy Control (GPC) signal from browsers and
devices. If your browser sends GPC, we will record an opt-out for the current
device/browser even if you do not interact with the toggles above.

You can also email [PRIVACY_CONTACT_EMAIL] with the subject "CCPA Opt-Out".
```

---

## GDPR data subject rights — explanatory text

```
**Right of access (Art. 15 GDPR)** — You can ask whether we process your
personal information and, if so, ask for a copy in a portable format.

**Right to rectification (Art. 16)** — You can ask us to correct inaccurate
information and to complete information that is incomplete.

**Right to erasure (Art. 17)** — You can ask us to delete your personal
information. We will do so unless we have a compelling legal basis to retain
it (e.g., to comply with a legal obligation, defend legal claims, or where
processing is necessary for the exercise of freedom of expression).

**Right to restrict processing (Art. 18)** — You can ask us to stop using your
information temporarily — for example, while we verify a rectification request.

**Right to data portability (Art. 20)** — Where we process your information
based on your consent or to perform our contract with you, you can ask us to
provide it in a structured, commonly used, machine-readable format, and you
can ask us to transmit it to another controller.

**Right to object (Art. 21)** — Where we process your information based on our
legitimate interests, you can object. If you object, we will stop unless we
have compelling legitimate grounds that override your interests.

**Right to withdraw consent (Art. 7(3))** — Where we process your information
based on your consent, you can withdraw at any time. This does not affect the
lawfulness of processing before the withdrawal.

**Right to lodge a complaint (Art. 77)** — You can complain to your local
supervisory authority. A list is at <https://edpb.europa.eu/about-edpb/about-edpb/members_en>.
```

---

## "Changes to this policy" — clear notice clause

```
We may update this policy from time to time. The "Last updated" date at the
top reflects the most recent change. For material changes — including changes
to the categories of personal information we collect, the purposes for which
we process it, the parties with whom we share it, or your rights — we will
notify you before the change takes effect by:

- Displaying a banner or in-app notice
- Sending an email to the address associated with your account
- Posting a prominent notice on our homepage

Your continued use of the Service after the change becomes effective
constitutes acceptance of the updated policy. If you do not agree, you can
delete your account before the change takes effect.

A history of prior versions is available on request.
```

---

## Disclaimer (always end the policy with this)

```
*This privacy policy was prepared with reference to the requirements of the EU
General Data Protection Regulation, the UK GDPR and Data Protection Act 2018,
the California Consumer Privacy Act (as amended by the California Privacy
Rights Act), the comprehensive privacy laws of every other US state in effect
as of [LAST_UPDATED_DATE], the Children's Online Privacy Protection Act and
the 2025 amendments to the COPPA Rule, the Brazilian Lei Geral de Proteção de
Dados, Canadian PIPEDA and Quebec Law 25, the Australian Privacy Act and
Australian Privacy Principles, the Swiss revFADP, and other applicable laws.*

*It is intended as a starting point. It is **not a substitute for advice from
a qualified attorney** licensed in your jurisdiction. Before publishing,
please have it reviewed by privacy counsel — particularly if your product
handles health, financial, biometric, genetic, children's, or other sensitive
information; if you operate in heavily regulated industries; or if you market
in jurisdictions with novel or rapidly evolving privacy regimes.*

*[ENTITY_LEGAL_NAME] is responsible for the accuracy of the disclosures
above. Discrepancies between this policy and our actual practices are
themselves a privacy violation; please report any you spot to
[PRIVACY_CONTACT_EMAIL].*
```
