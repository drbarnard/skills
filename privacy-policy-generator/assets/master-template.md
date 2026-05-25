<!--
MASTER PRIVACY POLICY TEMPLATE
==============================
This is the skeleton the privacy-policy-generator skill fills in.

Conventions:
- Bracketed UPPERCASE = placeholders the skill MUST fill from interview answers
- {{double-brace blocks}} = conditional blocks; include only if the condition is true
- HTML comments = generation instructions for the skill, MUST be stripped from output
- All section headers use # / ## / ### markdown

Drop empty (unused) sections rather than leaving them with "N/A" filler — but keep
the legal disclaimer at the end ALWAYS.
-->

# Privacy Policy

**Last updated:** [LAST_UPDATED_DATE]
**Effective date:** [EFFECTIVE_DATE]

{{#if include_summary_table}}
## At a glance

| Topic | Summary |
|---|---|
| Who we are | [ENTITY_LEGAL_NAME], based in [ENTITY_COUNTRY] |
| What we collect | [SHORT_DATA_SUMMARY — e.g., "Account info, usage data, device identifiers, and the content you create"] |
| Why we collect it | [SHORT_PURPOSE_SUMMARY] |
| Who we share it with | [SHORT_SHARING_SUMMARY] |
| Your choices | You can access, correct, delete, export, or restrict your data. See [Section 13](#13-your-rights-and-choices). |
| Contact | [PRIVACY_CONTACT_EMAIL] |

*This summary is for convenience only. The full policy below controls.*
{{/if}}

---

## 1. About this policy

This Privacy Policy explains how [ENTITY_LEGAL_NAME] (**"we,"** **"us,"** or **"[ENTITY_SHORT_NAME]"**) collects, uses, shares, and protects information about you when you use [PRODUCT_NAME] (the **"[PRODUCT_SHORT_NAME]"** or **"Service"**), including our {{#if has_ios}}iOS app{{/if}}{{#if has_android}}{{#if has_ios}}, {{/if}}Android app{{/if}}{{#if has_web}}{{#if has_ios_or_android}}, and {{/if}}website at [WEBSITE_URL]{{/if}}.

This policy uses some defined terms in **bold**. We have tried to write in plain English. Where we use a legal term of art (like **"controller"** or **"sale"**), we explain what it means in context.

This policy is a description of our practices, not a contract you accept by using the Service. Where the law requires your **consent** for a specific kind of processing (for example, GDPR consent under Article 6(1)(a) or 9(2)(a), App Tracking Transparency, marketing communications), we ask for that consent separately and you can withdraw it at any time. Where a particular feature is offered on the basis of a contract with you, the relevant terms govern that feature.

---

## 2. Who we are

The **controller** of your personal information (or, for our California users, the **"business"**) is:

> **[ENTITY_LEGAL_NAME]**
> [ENTITY_POSTAL_ADDRESS]
> [ENTITY_COUNTRY]

You can reach our privacy team at **[PRIVACY_CONTACT_EMAIL]**{{#if has_privacy_form}} or via our privacy request form at [PRIVACY_FORM_URL]{{/if}}.

{{#if has_dpo}}
Our **Data Protection Officer** (DPO) can be reached at **[DPO_EMAIL]**.
{{/if}}

{{#if has_eu_representative}}
Our **EU representative** under GDPR Article 27 is:
> [EU_REP_NAME]
> [EU_REP_ADDRESS]
> [EU_REP_EMAIL]
{{/if}}

{{#if has_uk_representative}}
Our **UK representative** under UK GDPR Article 27 is:
> [UK_REP_NAME]
> [UK_REP_ADDRESS]
> [UK_REP_EMAIL]
{{/if}}

---

## 3. The information we collect

We collect the categories of information below. Where a category contains items you provide directly, we mark it **"You give us"**. Where it is collected automatically when you use the Service, we mark it **"Collected automatically"**. Where we receive it from another source, we mark it **"From third parties"**.

<!--
For each category the user actually collects, include a subsection. Skip categories that don't apply.
Use the Apple App Privacy Details taxonomy as the spine, but add categories outside it as needed
(biometric, genetic, government IDs, special-category data, etc.).
-->

{{#if collects_account_info}}
### 3.1 Account and contact information *(You give us)*
[LIST_OF_FIELDS — e.g., "Your name, email address, profile photo, [STATE/COUNTRY], password (stored as a hash), and any optional profile fields you fill in."]
{{/if}}

{{#if collects_auth_info}}
### 3.2 Authentication identifiers *(You give us / From third parties)*
When you sign in with [Sign in with Apple / Google / Facebook / [OTHER_AUTH_PROVIDERS]], we receive [LIST — typically a unique user ID, your email (unless you elect to hide it via Sign in with Apple), and basic profile information]. We do not receive your social-account password.
{{/if}}

{{#if collects_payment_info}}
### 3.3 Payment and billing information *(You give us / From third parties)*
Subscriptions and in-app purchases are processed by [Apple / Google / Stripe / PayPal / [OTHER]]. We receive [LIST — e.g., "transaction IDs, the subscription tier you purchased, purchase and renewal dates, and the country of the storefront"], but we **do not** receive your full payment card number or bank credentials.
{{/if}}

{{#if collects_user_content}}
### 3.4 Content you create *(You give us)*
[DESCRIBE — e.g., "Photos, videos, notes, messages, files, gameplay content, journal entries, or other content you create, upload, or store within the Service."]
{{/if}}

{{#if collects_communications}}
### 3.5 Messages and support correspondence *(You give us)*
When you contact us for support (via [in-app chat / email / [OTHER]]), we keep a record of the conversation and any attachments you send.
{{/if}}

{{#if collects_location}}
### 3.6 Location information *(Collected automatically / You give us)*
[CHOOSE: "Precise location (latitude/longitude with accuracy of a few meters)" / "Approximate location (city or region only)" / "Both, depending on the feature."] We use this to [PURPOSE — e.g., "show you nearby content," "trigger geofenced reminders," "calibrate workouts," "provide region-appropriate features"].

You control location access via your device's settings. {{#if uses_background_location}}This app uses **background location**, which means we may access your location even when the app is not open. You can revoke this at any time in **Settings → Privacy & Security → Location Services**.{{/if}}
{{/if}}

{{#if collects_health_data}}
### 3.7 Health and fitness data *(You give us / From HealthKit)*
[DESCRIBE — e.g., "With your explicit permission, we read [data types] from Apple Health and write [data types] back. We use this only to [purpose]."]

**We never use Health data for advertising or marketing.** We do not share Health data with third parties for their own purposes. We retain Health data only on your device unless you explicitly enable sync; if you enable sync, the data is encrypted in transit and at rest on our servers.

Apple's HealthKit framework includes data such as workouts, heart rate, sleep, nutrition, body measurements, mindfulness sessions, and clinical health records. We access only the data types we have requested permission for, and only after you grant permission in iOS.
{{/if}}

{{#if collects_biometric}}
### 3.8 Biometric information *(You give us / Collected automatically)*
[DESCRIBE THE BIOMETRIC PROCESSING. If using only on-device biometrics like Face ID for authentication, say so — that data never leaves the device. If using off-device biometrics (face matching for identity verification, voiceprints, etc.), describe in detail.]

**Illinois residents:** Where we collect biometric information as defined in the Illinois Biometric Information Privacy Act (BIPA), we obtain your written release before doing so, retain it only as long as necessary for the original purpose (and no longer than [BIOMETRIC_RETENTION_PERIOD] in any case), store it with at least the standard of care we use for our other confidential information, and do not sell or otherwise profit from it.
{{/if}}

{{#if collects_contacts_or_calendar}}
### 3.9 Contacts, calendars, and reminders *(You give us)*
If you grant permission, we access [Contacts / Calendars / Reminders] to [PURPOSE]. We process this information [on-device only / on our servers]. We never upload your full address book unless explicitly noted.
{{/if}}

{{#if collects_camera_or_photos}}
### 3.10 Camera, microphone, and photos *(You give us)*
We access your [camera / microphone / photo library] when you [TRIGGER — e.g., "tap the camera button to add a photo to a post"]. We do not run the camera or microphone in the background. Photos and recordings are uploaded to our servers only when you choose to share or save them.
{{/if}}

### 3.11 Device and technical information *(Collected automatically)*
When you use the Service we collect:
- **Device identifiers**, including:
  - {{#if uses_idfv}}**Identifier for Vendors (IDFV)** — an Apple-provided per-publisher identifier that does not require ATT permission{{/if}}
  - {{#if uses_idfa}}**Identifier for Advertisers (IDFA)** — only if you have granted App Tracking Transparency permission. We use it to [PURPOSE]{{/if}}
  - {{#if uses_android_ad_id}}**Android Advertising ID (AAID)** — subject to your Android settings{{/if}}
  - {{#if uses_internal_user_id}}A pseudo-anonymous **user ID** we generate to associate sessions with your account{{/if}}
- **Device and OS information** — device model, operating system and version, app version, locale, time zone, screen size, available storage
- **Network information** — IP address, internet service provider, mobile carrier, connection type
- **App diagnostics** — crash logs, performance metrics, error reports

### 3.12 Usage information *(Collected automatically)*
We log how you interact with the Service: which features you use, which screens you view, the buttons you tap, the time and duration of each session, and the events you generate (e.g., "completed onboarding," "saved a post"). We use this for product improvement, debugging, and the other purposes in Section 5.

{{#if uses_cookies_on_web}}
### 3.13 Cookies and similar technologies *(Collected automatically — web only)*
Our website uses cookies, local storage, and similar technologies. See [Section 16](#16-cookies-and-similar-technologies) for the cookie table and your choices.
{{/if}}

{{#if collects_inferences}}
### 3.14 Inferences and derived data *(We generate)*
We may generate inferences about you (such as "[USER_INFERENCES — e.g., your fitness level, your topic interests, your subscription likelihood]") from the data above. These inferences are part of your personal information for purposes of CCPA/CPRA.
{{/if}}

{{#if has_special_category_data}}
### 3.15 Special category data
Some of the information above is considered **special category data** under GDPR Article 9 or **sensitive personal information** under CCPA/CPRA. This includes [LIST — health, biometric, genetic, racial, ethnic, religious, political, philosophical, sexual orientation, sex-life, trade union membership]. We process this only with [your explicit consent / on the basis of [LAWFUL BASIS]] and only for the purpose of [PURPOSE]. You can withdraw your consent at any time via [METHOD].
{{/if}}

{{#if uses_ai_or_llm}}
### 3.16 Prompts and AI inputs *(You give us)*
When you use [AI_FEATURE_NAME], the prompts and inputs you provide are sent to [AI_PROVIDER — e.g., OpenAI, Anthropic, Google] to generate a response. **[AI_PROVIDER] does not use your inputs to train its models** under our agreement{{#if ai_data_retention}}, and stores them for at most [RETENTION_PERIOD]{{/if}}. We retain your prompts and AI outputs for [OUR_RETENTION_PERIOD] to [PURPOSE].
{{/if}}

---

## 4. How we collect information

We collect information:

1. **Directly from you** when you register, fill in fields, create content, or contact us.
2. **Automatically** when you use the Service — through the [SDK_LIST_SUMMARY — e.g., "Apple/Google platform services, our analytics SDKs, our crash reporter, and our subscription provider"].
3. **From third parties** — when you sign in with a third-party identity provider, when an app-store delivers a transaction confirmation, or when [OTHER_THIRD_PARTY_SOURCE].

---

## 5. How we use information (purposes of processing)

We use information for the following purposes:

| Purpose | What this means | Categories of data used |
|---|---|---|
| **Provide the Service** | Create your account, deliver core features, sync content across your devices | Account info, content, device info, usage |
| **Process transactions** | Process purchases, subscriptions, refunds, and chargebacks | Payment info, account info |
| **Customer support** | Respond to your questions, troubleshoot, and resolve disputes | Support correspondence, account info, device info, diagnostics |
| **Improve and develop the Service** | Understand which features are used, fix bugs, test improvements, plan new features | Usage data, diagnostics, device info |
| **Personalise** | Tailor content, recommendations, and onboarding to you | Usage data, inferences, account info |
| **Security and fraud prevention** | Detect and prevent fraud, abuse, account compromise, and policy violations | Device info, identifiers, usage data |
| **Communicate with you** | Send service announcements, security notices, and (with your permission) marketing | Account info, contact info |
{{#if uses_advertising}}
| **Show and measure advertising** | [DESCRIBE — see Section 9] | Identifiers, usage data, inferences |
{{/if}}
| **Comply with law** | Respond to lawful requests, enforce our terms, defend legal claims | Any category as required |

{{#if has_eu_or_uk_users}}
---

## 6. Legal bases for processing (EEA, UK, Switzerland)

If you are in the EEA, UK, or Switzerland, we rely on the following lawful bases under GDPR Article 6 (and the equivalent provisions of UK GDPR and the Swiss revFADP):

| Purpose | Lawful basis |
|---|---|
| Providing the core Service | **Contract** (GDPR Art. 6(1)(b)) — necessary to perform the agreement with you |
| Processing payments and subscriptions | **Contract** (GDPR Art. 6(1)(b)) |
| Customer support | **Contract** (GDPR Art. 6(1)(b)) and **legitimate interests** (Art. 6(1)(f)) in resolving your issues |
| Improving the Service, debugging, analytics | **Legitimate interests** (Art. 6(1)(f)) in operating and improving our product. We balance our interests against your privacy and limit data to what is necessary. |
| Security and fraud prevention | **Legitimate interests** (Art. 6(1)(f)) and, where applicable, **legal obligation** (Art. 6(1)(c)) |
| Marketing communications | **Consent** (Art. 6(1)(a)) where required, or **legitimate interests** (Art. 6(1)(f)) for service-related messages to existing users (with opt-out) |
| Compliance with law | **Legal obligation** (Art. 6(1)(c)) |
{{#if processes_special_category}}
| Special category data ([LIST]) | **Explicit consent** (Art. 9(2)(a)) {{#if has_other_art9_basis}}or [OTHER ART. 9 BASIS]{{/if}} |
{{/if}}

You have the right to object to processing based on legitimate interests — see [Section 13](#13-your-rights-and-choices).
{{/if}}

---

## 7. How we share information

We share information only in the ways described below. We do **not** sell your personal information in the everyday sense of the word{{#if shares_for_cross_context_ads}}, although some of our advertising and analytics activities are treated as "sale" or "sharing" under California law — see [Section 19](#19-notice-to-california-residents){{/if}}.

### 7.1 With our service providers (processors)

We use third-party companies to perform services on our behalf and under our instructions. These companies are bound by contract to use your data only to provide services to us and not for their own purposes. The categories are described in [Section 8](#8-third-party-services-and-sdks-we-use).

### 7.2 With other users (where you direct us)

[DESCRIBE — e.g., "If you choose to publish content, share a list with another user, or join a group, the content and your profile become visible to other users you have shared with. You control these settings within the app."]

{{#if shares_with_independent_third_parties}}
### 7.3 With independent third parties

We share certain information with third parties acting as independent controllers (not as our service providers). Specifically:

[LIST — for each independent third party: name, data shared, purpose, link to their privacy policy.]
{{/if}}

### 7.4 In connection with corporate transactions

If we are involved in a merger, acquisition, financing, reorganisation, bankruptcy, or sale of assets, your information may be transferred to the acquiring entity. We will notify you (via email or in-app notice) before your information is transferred and becomes subject to a different privacy policy.

### 7.5 For legal reasons

We may disclose information if we believe in good faith that doing so is necessary to:
- Comply with applicable law, regulation, legal process, or governmental request
- Enforce our Terms of Service and other agreements
- Detect, prevent, or address fraud, security, or technical issues
- Protect the rights, property, or safety of us, our users, or the public

Where lawful and reasonable, we will notify you before disclosing your information in response to a legal request.

### 7.6 With your consent

We may share information with third parties when you direct us to or otherwise consent.

---

## 8. Third-party services and SDKs we use

We use the following third parties to operate the Service. For each, we link to the provider's own privacy policy, where you can learn more about their practices.

<!--
For each third party the user actually uses, render a row. Use third-party-sdks.md
for canonical names, URLs, and disclosure text. ALWAYS include the provider's
legal name, what data they receive, the purpose, their privacy policy URL, and
their processing location.
-->

| Provider | Purpose | Data shared | Provider's policy |
|---|---|---|---|
| [PROVIDER_1] | [PURPOSE_1] | [DATA_1] | [LINK_1] |
| [PROVIDER_2] | [PURPOSE_2] | [DATA_2] | [LINK_2] |
| ... | ... | ... | ... |

Apple's StoreKit, Apple Push Notifications (APNs), Sign in with Apple, and the App Store itself are not optional dependencies of an iOS app, and Apple's privacy policy applies to its handling of that data: <https://www.apple.com/legal/privacy/>.

{{#if uses_google_play}}
Google's equivalent services apply on Android: <https://policies.google.com/privacy>.
{{/if}}

---

{{#if uses_advertising_or_analytics}}
## 9. Advertising and analytics

### 9.1 Analytics

We use [ANALYTICS_PROVIDERS] to understand how users interact with the Service so we can improve it. These providers receive [DATA_LIST]. We have configured them to [PRIVACY_SETTINGS — e.g., "anonymise IP addresses, disable user-level reporting where possible, and refrain from using your data for their own purposes"].

### 9.2 Advertising

{{#if shows_third_party_ads}}
The Service displays third-party advertising provided by [AD_PROVIDERS]. These providers may use cookies, advertising identifiers (such as IDFA on iOS or AAID on Android), and similar technologies to deliver ads they believe are relevant to you, to measure the performance of those ads, and to combat fraud. They may combine information they collect from the Service with information they collect from other apps and websites.

On iOS, you can use **App Tracking Transparency** to deny apps permission to track you. On Android, you can reset or delete your Advertising ID via **Settings → Privacy → Ads**. You can also opt out of personalised advertising at the network level via:
- Digital Advertising Alliance (US): <https://optout.aboutads.info/>
- European Interactive Digital Advertising Alliance (EU): <https://www.youronlinechoices.eu/>
- Digital Advertising Alliance of Canada: <https://youradchoices.ca/>
- AppChoices (mobile): <https://youradchoices.com/appchoices>
{{/if}}

{{#if uses_attribution}}
### 9.3 Attribution

We use [ATTRIBUTION_PROVIDER — AppsFlyer / Adjust / Branch / Singular / etc.] to measure how effective our marketing is — for example, to understand which app-install campaign brought you to us. This service receives [DATA — typically IDFA (if you allow), IP address, install timestamp, and a few non-personally-identifying device attributes].
{{/if}}
{{/if}}

---

## 10. International data transfers

We are based in [ENTITY_COUNTRY]. The Service may be operated from, and your information may be stored and processed in, [PRIMARY_HOSTING_COUNTRIES — e.g., "the United States, the European Union, and any other country where our service providers maintain facilities"].

{{#if has_eu_or_uk_users}}
When we transfer personal information from the EEA, UK, or Switzerland to a country that has not been recognised as providing an adequate level of protection, we rely on:
- **Standard Contractual Clauses** approved by the European Commission (and, for UK transfers, the UK International Data Transfer Addendum or UK IDTA)
- **The EU-US Data Privacy Framework** (and the UK and Swiss extensions) for transfers to participating US-based providers
- **Your explicit consent** in limited cases
- **Derogations under GDPR Article 49** where applicable (e.g., transfer necessary for the performance of our contract with you)

You can request a copy of the safeguards we use for a particular transfer by contacting us at [PRIVACY_CONTACT_EMAIL].
{{/if}}

---

## 11. How long we keep information (retention)

We keep personal information for as long as necessary to provide the Service and fulfil the purposes described in this policy, unless a longer retention period is required or permitted by law.

| Category | Retention period |
|---|---|
| Account information | While your account is active, then deleted within [DELETION_PERIOD — e.g., "30 days"] of deletion |
| Subscription and transaction records | At least [REQUIRED_TAX_PERIOD — typically "7 years"] to comply with tax, accounting, and consumer-protection law |
| Content you create | Until you delete it or delete your account |
| Diagnostic and crash logs | Up to [DIAGNOSTIC_PERIOD — typically "90 days"] |
| Support correspondence | Up to [SUPPORT_PERIOD — typically "3 years"] for service quality and dispute resolution |
| Backups | Backups containing your data are rotated and overwritten within [BACKUP_PERIOD — typically "90 days"] |
{{#if has_children_data}}
| Personal information of children | Retained only as long as necessary for the specific purpose for which it was collected, per 16 C.F.R. § 312.10. Our written retention policy is available on request. |
{{/if}}

When we no longer need information, we delete or anonymise it. Anonymised information that can no longer be linked to you may be kept for analytical purposes indefinitely.

---

## 12. Information security

We use industry-standard administrative, technical, and physical safeguards to protect information against unauthorised access, alteration, disclosure, or destruction. These include:

- Encryption in transit (TLS 1.2 or higher) and at rest
- Access controls and authentication on our internal systems
- Logging and monitoring of access to user data
- [OTHER_SAFEGUARDS — e.g., SOC 2, ISO 27001, pen testing]

No system is perfectly secure. If we ever become aware that your personal information has been compromised in a way that creates a risk to you, we will notify you and the relevant regulators as required by law.

---

## 13. Your rights and choices

You have rights over your personal information. The specific rights depend on where you live, but at a minimum we offer everyone the following:

- **Access** — request a copy of the information we hold about you
- **Correction** — ask us to fix inaccurate information
- **Deletion** — ask us to delete your information (including via in-app account deletion in the app's [SETTINGS_PATH])
- **Export** — ask us to provide your information in a portable, machine-readable format
- **Opt out of marketing** — unsubscribe at any time using the link in any marketing email, or by toggling marketing off in the app
- **Withdraw consent** — where we rely on your consent, you can withdraw it at any time (this does not affect the lawfulness of processing before withdrawal)

### 13.1 How to exercise your rights

Email us at **[PRIVACY_CONTACT_EMAIL]**{{#if has_privacy_form}} or fill out the form at [PRIVACY_FORM_URL]{{/if}}. We may need to verify your identity before responding — we will ask only for the minimum information necessary.

We will respond within the timeframes required by applicable law (generally within 30 days under GDPR, within 45 days under CCPA, with one allowable extension).

Region-specific rights — including rights for residents of California, the EEA, the UK, Brazil, Canada, and other jurisdictions — are described in [Sections 19–25](#19-notice-to-california-residents).

### 13.2 Right to lodge a complaint

You can complain to your local data-protection authority if you believe we have violated your privacy rights. We would appreciate the chance to address your concern first — please contact us at [PRIVACY_CONTACT_EMAIL].

---

## 14. Children's privacy

{{#if app_is_for_children}}
The Service is directed to children under 13 and complies with the Children's Online Privacy Protection Act (COPPA) and equivalent laws in other jurisdictions.

**Personal information we collect from children:** [LIST_OF_DATA]
**How we use it:** [LIST_OF_PURPOSES]
**Whether we disclose it to third parties:** [DETAIL — if yes, identify recipients and purposes; if no, say so]

**Parents' rights:** A parent has the right to review the personal information we have collected from their child, to direct us to delete it, to refuse further collection or use, and to consent to the collection and use of their child's personal information without consenting to its disclosure to third parties. To exercise these rights, please contact [CHILDRENS_PRIVACY_CONTACT].

**Our verifiable parental consent method:** [METHOD — e.g., "credit-card verification (no charge applied), government-ID verification via [PROVIDER], or video call with a trained representative"].

**Our data retention policy for children's personal information:** We keep children's personal information only as long as reasonably necessary to fulfil the purpose for which it was collected and not for any secondary purpose. Specifically: [DETAILS]. Our complete written retention policy is available on request.
{{else}}
The Service is **not directed to children under 13 (or the equivalent minimum age in your jurisdiction)**, and we do not knowingly collect personal information from children under that age. If you are under 13, please do not use the Service.

If you are a parent or guardian and believe we have collected personal information from your child, please contact us at [PRIVACY_CONTACT_EMAIL] and we will delete the information promptly.

{{#if might_be_accessed_by_minors}}
**For users between 13 and 18:** Some of our processing requires your consent, and the age of digital consent varies by jurisdiction (13 in the US, 13–16 in EU member states, 13 in the UK, 14 in South Korea, 16 in Brazil for sensitive data, 18 in India). We do not knowingly process the personal information of users below the digital age of consent in their jurisdiction without verifiable parental consent.

**California residents under 16:** We do not sell or share your personal information unless you (if you are 13–15) or your parent or guardian (if you are under 13) has opted in.
{{/if}}
{{/if}}

---

{{#if uses_automated_decisions_or_profiling}}
## 15. Automated decision-making and profiling

We use the following automated processes that may have a significant effect on you:

[FOR EACH AUTOMATED PROCESS:
- What it does (e.g., "recommends content," "suggests friends," "scores risk of fraud," "personalises pricing")
- The logic involved, in plain English
- The significance and likely consequences for you
- Whether a human reviews the outcome
- How to request human review or contest the outcome]

You have the right not to be subject to a decision based solely on automated processing — including profiling — that produces legal effects concerning you or similarly significantly affects you. To exercise this right, contact [PRIVACY_CONTACT_EMAIL].

**Colorado, Connecticut, and other US state residents:** You may opt out of "profiling in furtherance of decisions that produce legal or similarly significant effects." See your state's section below for how to opt out.
{{/if}}

---

{{#if has_web_companion}}
## 16. Cookies and similar technologies

Our website at [WEBSITE_URL] uses cookies and similar technologies. The table below describes each one, its purpose, and how to control it.

| Cookie / technology | Type | Purpose | Provider | Duration |
|---|---|---|---|---|
| [NAME] | [Strictly necessary / Functional / Analytics / Advertising] | [PURPOSE] | [PROVIDER] | [DURATION] |
| ... | ... | ... | ... | ... |

**Strictly necessary cookies** are required for the website to function and cannot be disabled. **Functional, analytics, and advertising cookies** are used only with your consent (where required by law) and can be managed via our cookie banner or by clicking "Cookie Settings" in our website footer.

You can also manage cookies in your browser settings. Note that disabling certain cookies may degrade your experience.
{{/if}}

---

{{#if sends_push_or_messages}}
## 17. Push notifications and in-app messages

With your permission, we send push notifications to your device for [PURPOSES — e.g., "service updates, reminders you have configured, and (rarely, with your opt-in) promotional content"]. You can disable push notifications at any time in [iOS: **Settings → Notifications → [APP_NAME]**] [Android: **Settings → Apps → [APP_NAME] → Notifications**].

We use [PUSH_PROVIDER — e.g., Firebase Cloud Messaging, OneSignal] to deliver push notifications. This service receives your device's push token and the message payload — see [Section 8](#8-third-party-services-and-sdks-we-use).
{{/if}}

---

## 18. Account creation and deletion

You can create an account in the app via [AUTH_METHODS]. You can delete your account at any time from within the app: **[DELETION_PATH — e.g., "Settings → Account → Delete Account"]**.

When you delete your account:
- Your account record is deactivated immediately and made inaccessible to you
- Your personal information is deleted from our production systems within [DELETION_PERIOD]
- Backups containing your data are overwritten within [BACKUP_PERIOD]
- Some information may be retained longer where required by law (e.g., transaction records for tax purposes), where necessary for security or fraud prevention, or in fully anonymised form for analytics

---

## 19. Notice to California residents (CCPA/CPRA, CalOPPA, Shine the Light)

This section supplements the rest of the policy and applies if you are a California resident.

### 19.1 Categories of personal information collected (12-month look-back)

In the past 12 months we have collected the following categories of personal information, as defined in Cal. Civ. Code § 1798.140(v):

| Category | Examples | Collected? |
|---|---|---|
| A — Identifiers | Real name, email, IP address, account login, IDFA, IDFV | [YES/NO] |
| B — Categories in Cal. Civ. Code § 1798.80(e) | Name, signature, address, phone, credit/debit card, employment | [YES/NO] |
| C — Protected classification characteristics | Age, gender, race, ethnicity, religion, etc. | [YES/NO] |
| D — Commercial information | Purchase history, subscription tier, products considered | [YES/NO] |
| E — Biometric information | [SPECIFY] | [YES/NO] |
| F — Internet or other electronic network activity | Browsing history within the Service, interaction with content | [YES/NO] |
| G — Geolocation data | [PRECISE / COARSE] | [YES/NO] |
| H — Sensory data | Audio, video, photos you upload | [YES/NO] |
| I — Professional or employment-related information | [SPECIFY] | [YES/NO] |
| J — Education information (non-public) | [SPECIFY] | [YES/NO] |
| K — Inferences from any of the above | Preferences, predispositions, predicted interests | [YES/NO] |
| L — Sensitive personal information (CPRA) | See § 19.2 below | [YES/NO] |

### 19.2 Sensitive personal information

We collect the following categories of **sensitive personal information**, as defined in Cal. Civ. Code § 1798.140(ae):

[LIST CATEGORIES — e.g., "Government-issued identifiers (Social Security number, driver's license number, passport number), precise geolocation, racial or ethnic origin, contents of mail/email/text messages where we are not the intended recipient, genetic data, biometric information used to uniquely identify a consumer, personal information concerning health, or personal information concerning sex life or sexual orientation"].

We use sensitive personal information only for purposes permitted by Cal. Code Regs. tit. 11 § 7027(m) — i.e., to perform services, prevent security incidents, resist fraudulent or illegal actions, ensure physical safety, perform short-term transient use, perform services on behalf of the business, verify or maintain quality, and comply with law. {{#if uses_spi_for_other_purposes}}We also use sensitive personal information for [OTHER PURPOSES — and we therefore offer the **Limit the Use of My Sensitive Personal Information** right described in § 19.5.]{{/if}}

### 19.3 Sources of personal information

We collect personal information from:
- You directly (when you register, fill in fields, or create content)
- Automatically (when you use the Service)
- Third parties: [LIST — e.g., identity providers, advertising and analytics partners, payment processors, fraud-prevention providers]

### 19.4 Business and commercial purposes for collection

We use personal information for the business and commercial purposes described in [Section 5](#5-how-we-use-information-purposes-of-processing). See also Cal. Code Regs. tit. 11 § 7002(b)–(c).

### 19.5 Sale and sharing of personal information

{{#if sells_or_shares_under_ccpa}}
California law defines **"sale"** to include exchanging personal information for monetary or other valuable consideration, and **"sharing"** to include disclosing personal information to a third party for cross-context behavioural advertising — even where no money changes hands.

We walk each third party individually below so that the classification is honest rather than boilerplate. (Most apps are surprised by how many of their disclosures fall into "share" — attribution SDKs and ad networks almost always do.)

| Category | Recipient | Purpose | "Sale" / "Share"? |
|---|---|---|---|
| Identifiers (IDFA, IDFV, IP, install metadata) | [ATTRIBUTION_PROVIDER — e.g., AppsFlyer / Adjust] | Marketing-attribution measurement (only with ATT) | **"Share"** under § 1798.140(ah) — measurement is cross-context behavioural-advertising-adjacent |
| Identifiers (IDFA, IP) + impression context | [AD_NETWORKS] | Targeted advertising | **"Sale"** or **"Share"** under § 1798.140(ad)/(ah) |
| Identifiers + product-interaction events | [ANALYTICS_PROVIDERS — Firebase / Mixpanel / Amplitude] | Product analytics under service-provider agreement | Not a sale/share — provider is bound by service-provider contract |
| Subscription / transaction records | [SUBSCRIPTION_PROVIDER — RevenueCat / Adapty] | Subscription management | Not a sale/share — provider is bound by service-provider contract |
| Support conversation contents | [SUPPORT_PROVIDER — Intercom / Zendesk] | Customer support | Not a sale/share — provider is bound by service-provider contract |
| ... | ... | ... | ... |

**You have the right to opt out** of the sale and sharing of your personal information. We honour the **Global Privacy Control (GPC)** signal as a valid opt-out request when sent from your browser. You can also opt out at any time by:
- Visiting **[OPT_OUT_URL — required link "Do Not Sell or Share My Personal Information"]**
- Using the in-app toggle at **Settings → Privacy → Do Not Sell or Share My Personal Information**
- Emailing **[PRIVACY_CONTACT_EMAIL]** with the subject line "CCPA Opt-Out"

**We do not knowingly sell or share the personal information of consumers under 16** without affirmative authorisation (from the consumer themselves if 13–15, or from a parent/guardian if under 13).
{{else}}
We do not sell or share your personal information as those terms are defined in Cal. Civ. Code § 1798.140(ad) and (ah).
{{/if}}

### 19.6 Your California rights

You have the following rights under the CCPA and CPRA:

- **Right to know** what personal information we collect, use, disclose, and sell or share (Cal. Civ. Code § 1798.100, § 1798.110, § 1798.115)
- **Right to delete** personal information (Cal. Civ. Code § 1798.105)
- **Right to correct** inaccurate personal information (Cal. Civ. Code § 1798.106)
- **Right to opt out** of the sale or sharing of personal information (Cal. Civ. Code § 1798.120)
- **Right to limit the use and disclosure** of sensitive personal information (Cal. Civ. Code § 1798.121)
- **Right to non-discrimination** for exercising any of these rights (Cal. Civ. Code § 1798.125)
- **Right to data portability** (Cal. Civ. Code § 1798.130(a)(2))

To exercise these rights, contact us as described in [Section 13](#13-your-rights-and-choices). You can also designate an authorised agent to make a request on your behalf.

We will respond within 45 days, with one allowable 45-day extension if reasonably necessary, and we will not discriminate against you for exercising any of these rights.

### 19.7 CalOPPA — Do Not Track

[Section 26](#26-do-not-track-and-global-privacy-control) describes how we respond to Do Not Track signals.

### 19.8 California "Shine the Light" (Cal. Civ. Code § 1798.83)

California residents may request information about our disclosures of personal information to third parties for those third parties' direct marketing purposes. To make such a request, please email [PRIVACY_CONTACT_EMAIL] with the subject "California Shine the Light Request."

---

## 20. Notice to other US state residents

If you are a resident of one of the following US states, you have additional rights under your state's comprehensive privacy law. The rights are similar across states but the procedures and the exact set differ — the table below is a quick reference; the full law of your state controls.

| State | Law | Effective | Right to know | Right to delete | Right to correct | Right to portability | Opt out of sale | Opt out of targeted ads | Opt out of profiling | UOOM honored | Appeal |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Virginia | VCDPA | 2023-01-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | ✓ |
| Colorado | CPA | 2023-07-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Connecticut | CTDPA | 2023-07-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Utah | UCPA | 2023-12-31 | ✓ | ✓ | — | ✓ | ✓ | ✓ | — | — | — |
| Texas | TDPSA | 2024-07-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Oregon | OCPA | 2024-07-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Montana | MCDPA | 2024-10-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Iowa | ICDPA | 2025-01-01 | ✓ | ✓ | — | ✓ | ✓ | — | — | — | — |
| Delaware | DPDPA | 2025-01-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| New Hampshire | NHCDPA | 2025-01-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Nebraska | NDPA | 2025-01-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| New Jersey | NJDPA | 2025-01-15 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Tennessee | TIPA | 2025-07-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | ✓ |
| Minnesota | MCDPA | 2025-07-31 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Maryland | MODPA | 2025-10-01 (applies 2026-04-01) | ✓ | ✓ | ✓ | ✓ | ✓ (strict — no sale of sensitive data) | ✓ | ✓ | ✓ | ✓ |
| Indiana | INCDPA | 2026-01-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | ✓ |
| Kentucky | KCDPA | 2026-01-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | ✓ |
| Rhode Island | RIDTPPA | 2026-01-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | — |
| Florida | FDBR | 2024-07-01 (large businesses only) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | ✓ |

To exercise any of these rights, contact us as described in [Section 13](#13-your-rights-and-choices). We will respond within 45 days, with one 45-day extension if reasonably necessary. You have the right to appeal a denial; instructions for appeal will be included in our denial response.

### 20.1 Texas-specific notice (TDPSA § 541.102(b))

{{#if sells_sensitive_or_biometric}}
**NOTICE:** We may sell your sensitive personal data.
**NOTICE:** We may sell your biometric personal data.
{{/if}}

### 20.2 Washington My Health My Data Act

{{#if collects_consumer_health_data}}
This sub-section is also our **Consumer Health Data Privacy Policy** for purposes of the Washington My Health My Data Act (Wash. Rev. Code § 19.373.030).

The categories of **consumer health data** we collect: [LIST]
The sources: [LIST]
The categories of consumer health data shared: [LIST]
The categories of third parties with whom we share consumer health data: [LIST]
How to exercise rights: as described in [Section 13](#13-your-rights-and-choices), plus the right to withdraw consent and the right to have your consumer health data deleted from our records and those of our affiliates, processors, contractors, and other third parties with whom we have shared the data.

We do not collect, use, or store **geofencing data** within 2,000 feet of any in-person healthcare service location for any of the purposes prohibited by Wash. Rev. Code § 19.373.060.
{{/if}}

### 20.3 Nevada (Nev. Rev. Stat. § 603A)

Nevada residents have the right to opt out of the future sale of certain "covered information" to other persons. To exercise this right, email [PRIVACY_CONTACT_EMAIL] with the subject "Nevada Opt-Out."

---

## 21. Notice to EEA, UK, and Swiss residents (GDPR / UK GDPR / revFADP)

If you are in the European Economic Area, the United Kingdom, or Switzerland, this section explains your rights and our compliance with the GDPR, the UK GDPR, and the Swiss revised Federal Act on Data Protection (revFADP).

### 21.1 Controller and representatives

The **controller** of your personal information is [ENTITY_LEGAL_NAME]. See [Section 2](#2-who-we-are).

### 21.2 Your rights

Subject to certain limitations, you have the right to:

- **Access** your personal information (GDPR Art. 15)
- **Rectify** inaccurate or incomplete information (Art. 16)
- **Erasure** (Art. 17) — the "right to be forgotten"
- **Restrict** processing (Art. 18)
- **Data portability** (Art. 20)
- **Object** to processing based on our legitimate interests (Art. 21)
- **Not be subject to a decision based solely on automated processing** (Art. 22)
- **Withdraw consent** at any time (Art. 7(3))
- **Lodge a complaint** with your local supervisory authority (Art. 77) — a list is at <https://edpb.europa.eu/about-edpb/about-edpb/members_en>

### 21.3 Lawful bases

The lawful bases on which we rely are described in [Section 6](#6-legal-bases-for-processing-eea-uk-switzerland).

### 21.4 International transfers

See [Section 10](#10-international-data-transfers) for our safeguards.

### 21.5 UK-specific notes

UK residents can lodge complaints with the **Information Commissioner's Office** at <https://ico.org.uk/make-a-complaint/>.

### 21.6 Swiss-specific notes

Swiss residents can lodge complaints with the **Federal Data Protection and Information Commissioner (FDPIC)** at <https://www.edoeb.admin.ch/>.

---

## 22. Notice to Brazilian residents (LGPD)

If you are in Brazil, the Lei Geral de Proteção de Dados (LGPD, Law No. 13,709/2018) applies. You have the right to:
- Confirm the existence of processing (Art. 18(I))
- Access your data (Art. 18(II))
- Correct incomplete, inaccurate, or out-of-date data (Art. 18(III))
- Anonymise, block, or delete unnecessary or excessive data (Art. 18(IV))
- Data portability to another service provider (Art. 18(V))
- Delete data processed with your consent (Art. 18(VI))
- Information about public and private entities with which we have shared your data (Art. 18(VII))
- Information about the possibility of refusing consent and the consequences (Art. 18(VIII))
- Revoke consent (Art. 18(IX))

To exercise these rights, contact [PRIVACY_CONTACT_EMAIL] or write to our Data Protection Officer at [DPO_EMAIL] (where applicable). You can also lodge a complaint with the **Autoridade Nacional de Proteção de Dados (ANPD)** at <https://www.gov.br/anpd/>.

---

## 23. Notice to Canadian residents (PIPEDA + Quebec Law 25)

If you are in Canada, the Personal Information Protection and Electronic Documents Act (PIPEDA) and, if you are in Quebec, "An Act respecting the protection of personal information in the private sector" (as substantially amended by Law 25) apply. You have the right to:
- Access your personal information
- Request correction
- Withdraw consent (subject to legal or contractual restrictions and reasonable notice)
- Lodge a complaint with the **Office of the Privacy Commissioner of Canada** at <https://www.priv.gc.ca/> or, in Quebec, the **Commission d'accès à l'information du Québec** at <https://www.cai.gouv.qc.ca/>

**Quebec residents** also have the right to: be informed of automated decisions affecting them, data portability (since 2024), and to know our use of cookies and similar technologies.

---

## 24. Notice to Australian residents (Privacy Act 1988)

If you are in Australia, the Privacy Act 1988 (Cth) and the Australian Privacy Principles (APPs) apply. You can request access to and correction of your personal information by contacting [PRIVACY_CONTACT_EMAIL]. Complaints can be lodged with the **Office of the Australian Information Commissioner** at <https://www.oaic.gov.au/>.

---

## 25. Notice to other jurisdictions

The rights and procedures in [Section 13](#13-your-rights-and-choices) are available globally. In particular:

- **New Zealand** — Privacy Act 2020 — complaints to the Office of the Privacy Commissioner (<https://www.privacy.org.nz/>)
- **Japan** — Act on the Protection of Personal Information (APPI) — complaints to the Personal Information Protection Commission (<https://www.ppc.go.jp/en/>)
- **South Korea** — Personal Information Protection Act (PIPA) — complaints to the Personal Information Protection Commission (<https://www.pipc.go.kr/eng/>)
- **China** — Personal Information Protection Law (PIPL) — separate consent required for cross-border transfers; complaints to the Cyberspace Administration of China
- **India** — Digital Personal Data Protection Act (DPDPA) — complaints to the Data Protection Board of India
- **South Africa** — Protection of Personal Information Act (POPIA) — complaints to the Information Regulator (<https://inforegulator.org.za/>)
- **UAE** — PDPL — complaints to the UAE Data Office
- **Saudi Arabia** — PDPL — complaints to the Saudi Data and AI Authority (SDAIA)

---

## 26. Do Not Track and Global Privacy Control

**Do Not Track (DNT):** Most browsers offer a "Do Not Track" setting. Because there is no industry consensus on how to respond to DNT signals, we do not respond to them at this time.

**Global Privacy Control (GPC):** Our website honours the Global Privacy Control signal as a valid request to opt out of the sale and sharing of personal information under California, Colorado, Connecticut, and other state laws. See <https://globalprivacycontrol.org/>.

---

## 27. Changes to this policy

We may update this policy from time to time. When we do, we will update the **"Last updated"** date at the top. For material changes, we will give you notice through the Service (e.g., a banner, an in-app notice, or email) before the change takes effect. Your continued use of the Service after the change becomes effective constitutes acceptance of the updated policy.

A history of prior versions is available on request.

---

## 28. How to contact us

For any privacy question, request, or complaint, please contact us:

- **Email:** [PRIVACY_CONTACT_EMAIL]
{{#if has_privacy_form}}- **Web form:** [PRIVACY_FORM_URL]{{/if}}
- **Postal mail:** [ENTITY_LEGAL_NAME], [ENTITY_POSTAL_ADDRESS]
{{#if has_phone}}- **Phone:** [PRIVACY_PHONE]{{/if}}

{{#if has_eu_representative}}**EU Representative:** [EU_REP_NAME], [EU_REP_EMAIL]{{/if}}

{{#if has_uk_representative}}**UK Representative:** [UK_REP_NAME], [UK_REP_EMAIL]{{/if}}

{{#if has_dpo}}**Data Protection Officer:** [DPO_EMAIL]{{/if}}

---

## 29. Legal disclaimer

*This privacy policy was generated using a template informed by the requirements of GDPR, the UK GDPR, the California Consumer Privacy Act and the California Privacy Rights Act, the comprehensive privacy statutes of every other US state in effect as of [LAST_UPDATED_DATE], COPPA and the 2025 amendments to the COPPA Rule, the Brazilian LGPD, Canadian PIPEDA and Quebec Law 25, the Australian Privacy Principles, and other applicable laws.*

*It is intended as a starting point. It is **not a substitute for advice from a qualified attorney** licensed in your jurisdiction. Before publishing, please have it reviewed by privacy counsel — particularly if your product handles health, financial, biometric, genetic, children's, or other sensitive information; if you operate in heavily regulated industries; or if you market in jurisdictions with novel or rapidly evolving privacy regimes.*

*[ENTITY_LEGAL_NAME] is responsible for the accuracy of the disclosures above. Discrepancies between this policy and our actual practices are themselves a privacy violation; please report any you spot to [PRIVACY_CONTACT_EMAIL].*
