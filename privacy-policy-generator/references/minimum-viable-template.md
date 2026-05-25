# Minimum-viable privacy policy template

For small consumer apps that don't yet justify the full 29-section structure in `assets/master-template.md`. Use this when ALL of the following are true:

- No user accounts (or accounts are device-anonymous like RevenueCat / Amplitude IDs)
- No advertising SDKs, no attribution SDKs, no cross-context behavioral advertising
- No health data, no biometric data, no financial account data, no children's data, no government identifiers
- One or two analytics SDKs, one subscription SDK, maybe one LLM/AI feature, maybe one crash reporter
- Worldwide consumer market, but not yet operating at a scale that triggers EU rep / DPO / large-scale-processing requirements

This template covers ~80% of indie iOS launches. As soon as you cross one of the lines above (add an attribution SDK, expand to ad-supported, integrate HealthKit, target users under 13, etc.) **graduate to the full template** at `assets/master-template.md`.

---

## When to use which template

| Situation | Use |
|---|---|
| First launch, indie, no accounts, no ads | This template |
| You've added an attribution SDK, ad network, or cross-context advertising | Full template |
| You collect health, biometric, financial, or children's data | Full template |
| You operate at a scale requiring EU rep / DPO / Art. 30 records | Full template |
| You have B2B users (controller-vs-processor distinction matters) | Full template |
| You operate in a jurisdiction with stricter local rules (China PIPL, India DPDPA at scale, etc.) | Full template plus the relevant `references/international-laws.md` section |

---

## The lean section list (in order)

| # | Section | Required by | In full template as |
|---|---|---|---|
| 1 | About this policy | Best practice | Section 1 |
| 2 | At a Glance summary + Notice at Collection | CCPA notice-at-collection, FTC plain-language | Sandwiched between front-matter and Section 1 |
| 3 | Who we are | GDPR Art. 13(1)(a), CCPA, all state laws | Section 2 |
| 4 | What we collect and why | GDPR Art. 13(1)(c), CCPA, all state laws | Sections 3, 4, 5 |
| 5 | How we use it (with GDPR legal bases) | GDPR Art. 13(1)(c)+(d) | Sections 5 + 6 |
| 6 | Who we share it with (table of processors) | GDPR Art. 13(1)(e), CCPA, App Store Guidelines | Sections 7 + 8 |
| 7 | International data transfers | GDPR Arts. 44-49 | Section 10 |
| 8 | How long we keep it | GDPR Art. 13(2)(a), CCPA, COPPA | Section 11 |
| 9 | Your rights | GDPR, CCPA, all state laws | Sections 13 + 19 + 20 + 21 + 22 + 23 + 24 |
| 10 | Children's privacy | COPPA, all child-rights regimes | Section 14 |
| 11 | Cookies, tracking, and DNT/GPC | CalOPPA, CCPA GPC requirement | Sections 16 + 26 |
| 12 | Information security | GDPR Art. 32, state breach laws | Section 12 |
| 13 | Changes to this policy | CalOPPA, best practice | Section 27 |
| 14 | Contact us | GDPR Art. 13(1)(a), CCPA, all | Section 28 |
| 15 | Legal disclaimer | Self-protection — mandatory | Section 29 |

15 sections, not 29. Most consumer apps need exactly this set.

---

## Template

```markdown
# Privacy Policy

**Effective Date:** [YYYY-MM-DD]
**Last Updated:** [YYYY-MM-DD]

## At a Glance

This summary serves as our **Notice at Collection** under the California Consumer Privacy Act and a plain-language overview for everyone else. The full legal text follows below.

- **[Account model.]** Concise statement: do users register? Anonymous? Etc.
- **What we collect.** One sentence per major data flow: on-device storage, analytics, subscriptions, AI features.
- **Sensitive personal information.** Either "we do not process sensitive personal information" or a brief list.
- **[AI processing — if applicable.]** What we send to LLM providers and what they do with it.
- **No tracking.** State whether you use IDFA / ATT / cross-app or cross-website tracking.
- **Your rights.** Brief framing.
- **Contact.** Email.

---

## 1. About this policy

[APP_NAME] is [one-sentence description]. This Privacy Policy explains what data [APP_NAME] handles, why, and what choices you have.

[APP_NAME] is operated by [ENTITY_LEGAL_NAME], [entity type, state, country]. [ENTITY_LEGAL_NAME] is the data controller for the purposes of the EU General Data Protection Regulation (GDPR) and the equivalent legal role under the California Consumer Privacy Act (CCPA/CPRA) and other US state privacy laws.

If you have any questions about this policy or your data, email us at [PRIVACY_EMAIL].

## 2. Who we are

[Entity legal name], a [LLC/Inc/Ltd] organized under the laws of [JURISDICTION]. Mailing address: [POSTAL_ADDRESS]. Contact: [PRIVACY_EMAIL].

## 3. What we collect and why

### 3.1 Data you provide

[List each category of user-provided data, e.g. account fields, in-app content, feedback. For each: what's collected and where it lives.]

### 3.2 Data collected automatically

[List each category, broken down by SDK:
- **[SDK_1].** [Identifier type, data fields, purposes.]
- **[SDK_2].** [...]
]

### 3.3 Data received from third parties

[List any data received from third parties, e.g., App Store transaction IDs from Apple.]

## 4. How we use your information

[List purposes, each with a GDPR legal basis annotation:
- **[Purpose 1].** [Description.] **Legal basis (GDPR):** [Contract / Legitimate interest / Consent / Legal obligation].
- **[Purpose 2].** [...]
]

[If you use AI/LLM: include the AI clause from `clause-library.md` § "AI / LLM as a product feature (no significant effects)".]

## 5. Who we share data with

We do not sell your personal data. We share limited data with the following service providers as needed to operate the app:

| Service | Role | What we share | Privacy policy |
|---|---|---|---|
| [SERVICE_1] | [Role] | [Data] | [URL] |
| [SERVICE_2] | [Role] | [Data] | [URL] |

All recipients above act as **service providers** (under California Consumer Privacy Act § 1798.140(ag)) or **processors** (under GDPR Art. 4(8)) bound by written agreements that restrict their use of personal information to the purposes described in this policy.

We do not share your data with advertisers or data brokers. We do not engage in cross-context behavioral advertising.

In the event [ENTITY_LEGAL_NAME] is involved in a merger, acquisition, or sale of assets, your data may be transferred. We will provide notice within the app before any such transfer takes effect.

## 6. International data transfers

[ENTITY_LEGAL_NAME] is based in [JURISDICTION]. Our service providers operate primarily in [JURISDICTIONS]. If you access [APP_NAME] from outside [JURISDICTION], your data will be transferred to and processed there.

For users in the EU/EEA, UK, or Switzerland, transfers of your personal data rely on the appropriate safeguards documented in each processor's published Data Processing Agreement. For details, see:

- [Processor 1 DPA URL]
- [Processor 2 DPA URL]

## 7. How long we keep your data

[Per-category retention.]

## 8. Your rights

You have the following rights regarding your personal information, regardless of where you live (specific jurisdictions may extend these):

- **Access.** Request a copy of the personal data we hold about you.
- **Rectification.** Request correction of inaccurate or incomplete data.
- **Erasure.** Request deletion of your data.
- **Restriction.** Request that we limit how we process your data.
- **Portability.** Receive your data in a structured, commonly used format.
- **Objection.** Object to processing based on legitimate interest.
- **Opt-out of sale or sharing** (we do not engage in either).
- **Non-discrimination** for exercising any of these rights.

**How we verify requests.** [If you don't have accounts, include the no-accounts verification clause from `clause-library.md` § "No-accounts pattern".]

**How to exercise your rights.** Email [PRIVACY_EMAIL]. We will acknowledge within 10 business days and respond within 45 calendar days.

**Right to lodge a complaint.** You may file a complaint with your national data protection authority.

[If you have EU/UK users: include the Art. 27 EU representative statement from `clause-library.md`.]

## 9. Children's privacy

[APP_NAME] is not designed for children under the age of 13. We do not knowingly collect personal information from children under 13. If you are a parent or guardian and believe your child has provided personal information to us, contact [PRIVACY_EMAIL] and we will delete any such information.

## 10. Cookies, tracking, and DNT/GPC

[Describe what cookies (if any) the app or website uses. If none: "We do not use cookies."]

[Describe ATT / IDFA stance for iOS apps. If you don't request: "The app does not request the iOS Advertising Identifier and does not present the App Tracking Transparency prompt."]

[DNT/GPC handling: see `clause-library.md` for boilerplate.]

## 11. Information security

We use industry-standard security practices to protect your data:

- All network traffic is encrypted in transit using HTTPS/TLS.
- On-device storage uses platform-provided encryption.
- Our service providers maintain their own security certifications.

No transmission over the internet or storage on a device is 100% secure. If a data breach affects your personal information, we will notify you and the relevant authorities as required by law.

## 12. Changes to this policy

We may update this policy from time to time. When we make material changes, we will display a notice within the app and update the effective date at the top. Continued use of [APP_NAME] after a material change means you accept the updated policy.

## 13. Contact us

For any privacy questions or to exercise your rights:

- **Email:** [PRIVACY_EMAIL]
- **Address:** [POSTAL_ADDRESS]

## 14. Previous versions

| Effective | Summary of changes |
|---|---|
| [YYYY-MM-DD] | Initial publication. |

## 15. Legal disclaimer

[Use the disclaimer from `assets/master-template.md`. Never strip it.]
```

---

## Graduating to the full template

When any of the following happens, replace this template with the full `assets/master-template.md`:

1. **You add a new SDK in a regulated category.** Attribution, ad networks, anything cross-customer-monetized → add the CCPA "Do Not Sell or Share" page, GPC honor commitment, and the relevant CCPA disclosures.
2. **You add health, biometric, financial, or children's data.** Each triggers a substantial new section.
3. **You expand to B2B.** Controller-vs-processor distinction, sub-processor list, DPA availability all need their own sections.
4. **You operate at GDPR scale.** Designating an EU representative, possibly a DPO, Art. 30 records of processing — each adds a section.
5. **You target users under 18.** COPPA, UK Children's Code, CA AADC each require their own treatment.
6. **You add EU/UK/Brazilian/Canadian/Australian users at scale.** Each jurisdiction's full notice section.
7. **You start using automated decisions with legal or significant effects.** GDPR Art. 22, state profiling opt-outs each need their own treatment.

Most apps don't trip any of these on day one. By the time they do, they're typically big enough to justify a real legal review anyway.
