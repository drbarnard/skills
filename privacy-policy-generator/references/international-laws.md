# International privacy laws reference

For each non-US privacy regime, this reference provides:
1. Citation and effective date
2. **What the privacy policy must disclose**
3. Data-subject rights
4. Drop-in clause language

Load this at Phase 5 (jurisdiction selection) and Phase 7 (generation).

---

## EU + EEA — GDPR (Regulation (EU) 2016/679)

Effective May 25, 2018. Applies to:
- Any controller/processor established in the EU/EEA
- Any controller/processor (anywhere in the world) offering goods/services to people in the EU/EEA, or monitoring behaviour of people in the EU/EEA (Art. 3 — extraterritorial scope)

The privacy policy must satisfy the Article 13 transparency obligations (when data is collected from the subject) or Article 14 (when collected from elsewhere).

### Article 13 — required disclosures (data collected from the subject)

> Where personal data relating to a data subject are collected from the data subject, the controller shall, at the time when personal data are obtained, provide the data subject with all of the following information:
>
> (a) the identity and the contact details of the controller and, where applicable, of the controller's representative;
> (b) the contact details of the data protection officer, where applicable;
> (c) the purposes of the processing for which the personal data are intended as well as the legal basis for the processing;
> (d) where the processing is based on point (f) of Article 6(1), the legitimate interests pursued by the controller or by a third party;
> (e) the recipients or categories of recipients of the personal data, if any;
> (f) where applicable, the fact that the controller intends to transfer personal data to a third country or international organisation and the existence or absence of an adequacy decision by the Commission, or in the case of transfers referred to in Article 46 or 47, or the second subparagraph of Article 49(1), reference to the appropriate or suitable safeguards and the means by which to obtain a copy of them or where they have been made available.

Plus the "further information necessary to ensure fair and transparent processing" in Art. 13(2):
- (a) the period for which the personal data will be stored, or if that is not possible, the criteria used to determine that period;
- (b) the existence of the rights to request access, rectification, erasure, restriction, portability, and to object;
- (c) where processing is based on consent, the right to withdraw consent at any time, without affecting the lawfulness of processing before withdrawal;
- (d) the right to lodge a complaint with a supervisory authority;
- (e) whether the provision of personal data is a statutory or contractual requirement, or a requirement necessary to enter into a contract, as well as whether the data subject is obliged to provide the personal data and the possible consequences of failure to provide such data;
- (f) the existence of automated decision-making, including profiling, referred to in Article 22(1) and (4) and, at least in those cases, meaningful information about the logic involved, as well as the significance and the envisaged consequences of such processing for the data subject.

### Article 14 — when data was NOT collected from the subject

Adds:
- (d) the categories of personal data concerned
- (f) from which source the personal data originate, and if applicable, whether it came from publicly accessible sources

Information must be provided "within a reasonable period after obtaining the personal data, but at the latest within one month."

### Article 12 — how

> Concise, transparent, intelligible and easily accessible form, using clear and plain language, in particular for any information addressed specifically to a child.

### Article 6 — lawful bases

The policy must identify which lawful basis applies to each purpose:
- (a) **Consent** — Art. 7 requirements: freely given, specific, informed, unambiguous; right to withdraw as easily as given.
- (b) **Contract** — performance of a contract with the data subject or pre-contractual measures.
- (c) **Legal obligation** — controller has a statutory duty.
- (d) **Vital interests** — life or death.
- (e) **Public interest / official authority.**
- (f) **Legitimate interests** — controller's or a third party's interests, balanced against the data subject's rights and freedoms. Children's data raises the threshold.

### Article 9 — special categories

Processing prohibited unless one of the exceptions applies. Most common: **explicit consent** (Art. 9(2)(a)) or **necessary for healthcare** (h). Categories: racial/ethnic origin, political opinions, religious or philosophical beliefs, trade union membership, genetic data, biometric data for unique identification, health data, sex life / sexual orientation.

### Articles 15–22 — data subject rights

- 15 — Access
- 16 — Rectification
- 17 — Erasure ("right to be forgotten")
- 18 — Restriction of processing
- 19 — Notification regarding rectification/erasure/restriction
- 20 — Data portability
- 21 — Object
- 22 — Right not to be subject to solely automated decision-making (including profiling) with legal or similarly significant effects

### Articles 44–49 — international transfers

Default rule: no transfer to a "third country" unless the country has an adequacy decision (Art. 45), or the transfer is subject to appropriate safeguards (Art. 46 — Standard Contractual Clauses, Binding Corporate Rules), or one of the Article 49 derogations applies.

**Post-Schrems II:** EU-US transfers via SCCs require a **Transfer Impact Assessment** and possibly supplementary measures. The **EU-US Data Privacy Framework** (DPF) replaces Privacy Shield for participating US importers (effective July 10, 2023).

### Articles 33–34 — breach notification

Controllers must notify the supervisory authority within 72 hours of becoming aware of a breach (Art. 33), and notify data subjects without undue delay where the breach is likely to result in a high risk to their rights and freedoms (Art. 34). Mention the breach-notification commitment in the policy (or in a separate security commitment).

### Article 27 — EU representative

A controller / processor not established in the EU but subject to Art. 3(2) must designate a written representative in the EU.

### Article 37 — DPO

Mandatory only if: (a) public authority; (b) core activities require regular and systematic monitoring of data subjects on a large scale; or (c) core activities consist of large-scale processing of special categories or criminal data. Most small apps do NOT need a DPO.

---

## United Kingdom — UK GDPR + Data Protection Act 2018

After Brexit, the UK adopted a substantially-identical version of GDPR ("UK GDPR") supplemented by the Data Protection Act 2018. The ICO is the regulator.

**Key differences from EU GDPR:**
- UK has its own adequacy framework
- UK adequacy with the EU is currently recognised (subject to periodic review)
- UK has its own SCCs (the **International Data Transfer Agreement** / IDTA) and an **International Data Transfer Addendum** to the EU SCCs
- The ICO has published its own children's-data code (the **Children's Code**, formerly the **Age Appropriate Design Code**)

### Policy obligations

Same as EU GDPR. The policy should reference both "GDPR" (for EU/EEA users) and "UK GDPR / DPA 2018" (for UK users). Drop the line:

> *If you are in the United Kingdom, the UK GDPR and the Data Protection Act 2018 apply. You may lodge a complaint with the Information Commissioner's Office at <https://ico.org.uk/make-a-complaint/>.*

### Data (Use and Access) Act 2025

Reforms to UK data law passed in 2025 — affects cookies (greater leeway for "low risk" purposes), legitimate interests (broader scope), automated decision-making. Minimal impact on policy text but worth mentioning to UK-based users in advisory.

---

## Switzerland — revFADP (Revised Federal Act on Data Protection)

Effective September 1, 2023. Largely parallels GDPR but with notable differences:
- Different definitions of "sensitive personal data" (includes genetic, biometric, social-security data)
- Mandatory **Register of Processing Activities** for companies of certain size
- Different penalty structure (criminal fines on individuals, not just civil on companies)
- Different breach-notification (no 72-hour rule; "as soon as possible")

Swiss residents may lodge complaints with the **Federal Data Protection and Information Commissioner (FDPIC)**.

The same article-13 style notice satisfies revFADP. Reference it as Switzerland's revFADP in the international section.

---

## ePrivacy Directive (2002/58/EC) — "Cookie Law"

Applies in EU/EEA/UK. Requires:
- **Prior consent** for any storage of (or access to) information on a user's device that is not strictly necessary to provide the service requested
- This covers cookies, local storage, SDKs that read device identifiers, fingerprinting

The ePrivacy Directive is implemented in each EU member state (e.g., UK PECR, France's CNIL guidelines). Cookie consent is what most cookie banners exist to satisfy.

For mobile apps: not a "cookie" but SDK initialisation that reads IDFA/AAID, sets local storage, or fingerprints the device requires the same prior consent. ATT (iOS) handles much of this on the iOS side, but consent for analytics SDKs is still needed for EU/EEA/UK users.

The pending **ePrivacy Regulation** (replaces the Directive) is not in force as of 2026 but has been in negotiation.

---

## Brazil — LGPD (Lei Geral de Proteção de Dados, Law No. 13,709/2018)

Effective August 2020 (enforcement: August 2021). Regulator: **ANPD (Autoridade Nacional de Proteção de Dados)**.

### 10 legal bases (Art. 7) — broader than GDPR's six

(I) consent; (II) compliance with legal/regulatory obligation; (III) public administration; (IV) studies by research entities; (V) execution of contract; (VI) regular exercise of rights in proceedings; (VII) protection of life or physical safety; (VIII) protection of health; (IX) legitimate interests; (X) credit protection.

### Article 9 — required notice contents

When obtaining consent, the controller must provide:
- (I) specific purpose of processing
- (II) duration of processing
- (III) controller's identification and contact information
- (IV) information about the data sharing (recipients, purpose)
- (V) responsibilities of agents
- (VI) data subject rights, with explicit mention of Art. 18

### Article 18 — data-subject rights

(I) confirmation of processing existence; (II) access; (III) correction; (IV) anonymisation, blocking, deletion of unnecessary data; (V) portability; (VI) deletion of consent-based data; (VII) information about sharing; (VIII) information about refusing consent and consequences; (IX) revocation of consent.

### DPO

Required for all controllers (Art. 41) — though ANPD has been permissive for small businesses.

### Special category data (Art. 11)

Sensitive: racial or ethnic origin, religious conviction, political opinion, trade union or religious/philosophical/political organisation membership, health or sex life, genetic or biometric. Requires specific consent or one of the limited exceptions.

### Children (Art. 14)

Specific protections for children (under 12) and adolescents (12-17). Children's data requires verifiable parental consent.

### International transfers (Arts. 33-36)

Allowed only to countries with adequate protection or with specific safeguards.

---

## Canada — PIPEDA (Personal Information Protection and Electronic Documents Act)

Effective April 13, 2000. Federal law applying to commercial activity. Regulator: **Office of the Privacy Commissioner of Canada**.

### 10 fair information principles (Schedule 1)

1. Accountability
2. Identifying Purposes
3. Consent
4. Limiting Collection
5. Limiting Use, Disclosure, and Retention
6. Accuracy
7. Safeguards
8. Openness (i.e., publicly available privacy policy)
9. Individual Access
10. Challenging Compliance

The privacy policy is what fulfills Principle 8 (Openness).

### Required disclosures

- Identification of an individual accountable for compliance
- The purposes for collection
- Description of the categories of personal information
- Categories of recipients
- Data subjects' rights (access, correction)
- How to make a complaint

### Reform

PIPEDA reform via Bill C-27 (Consumer Privacy Protection Act + AIDA) is in process. Not yet in force.

---

## Quebec — Law 25 (formerly Bill 64)

Effective in phases: September 2022, September 2023 (most provisions), September 2024 (portability).

**Substantial amendments to "An Act respecting the protection of personal information in the private sector":**
- **Mandatory privacy-impact assessments (PIAs)** for any acquisition, development, or overhaul of an information system involving personal info
- **Mandatory DPO** for every enterprise (the CEO is the default DPO if none is named)
- **Express, separated consent** for sensitive data
- **Plain language** privacy notice required (Art. 8.1)
- **Right to data portability** (since September 2024)
- **Right to be informed of automated decisions** (Art. 12.1) — including the principal factors and parameters used
- **Breach notification** to the Commission d'accès à l'information du Québec
- **Cross-border transfer PIAs** required

Add the Quebec-specific notice clause:

> *If you are in Quebec, you have rights under Quebec's Act respecting the protection of personal information in the private sector (as amended by Law 25), including the right to data portability and the right to be informed of and to contest decisions based exclusively on automated processing. You may lodge a complaint with the Commission d'accès à l'information du Québec at <https://www.cai.gouv.qc.ca/>.*

---

## Australia — Privacy Act 1988 + Australian Privacy Principles (APPs)

The 13 APPs:
1. Open and transparent management of personal information (requires a privacy policy)
2. Anonymity and pseudonymity
3. Collection of solicited personal information
4. Dealing with unsolicited personal information
5. Notification of collection
6. Use or disclosure
7. Direct marketing
8. Cross-border disclosure
9. Adoption, use, or disclosure of government related identifiers
10. Quality
11. Security
12. Access
13. Correction

### APP 1 — privacy policy must contain:
- Kinds of personal information collected and held
- How collected and held
- Purposes
- How an individual can access and correct their personal info
- How to complain about a breach + how the entity will deal with the complaint
- Whether the entity is likely to disclose information to overseas recipients + the countries (if practicable)

### 2024 reforms

The **Privacy and Other Legislation Amendment Act 2024** introduced:
- Statutory tort for serious invasions of privacy
- Children's Online Privacy Code (under development by the OAIC)
- New transparency requirements for automated decisions
- Stronger penalty regime

---

## New Zealand — Privacy Act 2020

Effective December 1, 2020. 13 Information Privacy Principles (IPPs). Mandatory breach notification. Regulator: **Office of the Privacy Commissioner**.

---

## Japan — APPI (Act on the Protection of Personal Information)

Significantly amended in 2022 + 2024. Regulator: **Personal Information Protection Commission (PPC)**.

### Key requirements:
- Identify "purpose of utilisation" specifically — broad-purpose statements are no longer enough
- Disclose the recipients of third-party transfers, including cross-border transfers
- Specifically named cross-border countries (e.g., transfers to the US require additional disclosure of US-specific data-protection environment)
- Sensitive data ("special care-required personal information"): consent required
- Data-subject rights: disclosure, correction, suspension of use, deletion, suspension of third-party provision

---

## South Korea — PIPA (Personal Information Protection Act)

One of the strictest privacy regimes globally. Regulator: **Personal Information Protection Commission (PIPC)**.

### Key requirements:
- Consent must be **separate and specific** for each purpose
- Separate consent for sensitive information (Art. 23) and unique identifiers
- Separate consent for third-party transfers
- Required disclosures (Art. 15(2)): purpose, items collected, retention period, refusal consequences
- Strong cross-border transfer rules
- Right to demand suspension of processing

---

## China — PIPL (Personal Information Protection Law)

Effective November 1, 2021. Regulator: **Cyberspace Administration of China (CAC)**.

### Key requirements:
- **Separate consent** for: cross-border transfers, sensitive information, providing personal info to third parties, public disclosure of personal info, processing using automated decision-making
- **Sensitive personal information** broadly defined (financial, health, location, religion, race, sexual orientation, biometric, minors under 14)
- **Localisation** for certain operators (critical information infrastructure operators must store data of Chinese citizens in China; cross-border transfer requires CAC security assessment, certification, or standard contract)
- **Data-subject rights** mirror GDPR
- **Children under 14**: separate parental consent + dedicated privacy policy for minors

### Special considerations for foreign apps

PIPL has extraterritorial scope. Foreign apps with Chinese users may need to:
- Designate a representative in China
- Localise certain data
- Comply with separate consent requirements

---

## India — DPDPA (Digital Personal Data Protection Act, 2023)

Enacted August 2023; rules being phased in 2024-2026. Regulator: **Data Protection Board of India**.

### Key requirements:
- Notice in clear and plain language, in English and (optionally) any of India's 22 scheduled languages
- Explicit, informed consent for processing
- **Children (under 18)** require verifiable parental consent and prohibition on targeted advertising, tracking, or behavioural monitoring of children
- Data-subject rights: access, correction, erasure, grievance redress
- Significant Data Fiduciaries (large processors) face additional obligations — DPO required

---

## South Africa — POPIA (Protection of Personal Information Act, 2013)

Effective for compliance July 1, 2021. Regulator: **Information Regulator**.

### Key requirements:
- 8 conditions for lawful processing (akin to GDPR principles)
- Notification of data subject when collecting (Section 18)
- Cross-border transfer restrictions (Section 72)
- Information Officer required for every responsible party

---

## UAE — Federal Decree-Law No. 45 of 2021 (PDPL)

Effective January 2, 2022 (full compliance 2023+). Regulator: **UAE Data Office**. Mirrors GDPR conceptually.

### DIFC and ADGM (free-zone regimes)

DIFC has its own Data Protection Law (Law No. 5 of 2020, similar to GDPR). ADGM has its own Data Protection Regulations 2021.

---

## Saudi Arabia — PDPL (Personal Data Protection Law)

Effective September 14, 2023. Regulator: **Saudi Data and AI Authority (SDAIA)**. Notable for cross-border transfer restrictions and broad consent requirements.

---

## Türkiye — KVKK (Personal Data Protection Law No. 6698)

Effective April 7, 2016. Regulator: **Turkish Data Protection Authority (Kişisel Verileri Koruma Kurumu, KVKK)**.

---

## Argentina — PDPL (Law 25.326)

In effect since 2000. Modern reform pending. Regulator: **Agency for Access to Public Information (AAIP)**.

---

## Mexico — LFPDPPP (Federal Law on the Protection of Personal Data Held by Private Parties)

In effect since 2010. Regulator: **INAI (formerly IFAI)**. Reform pending. Notable for "privacy notice" formalism — Mexican law has specific requirements for short, long, and abbreviated privacy notices.

---

## Multi-region notes

### Standard contractual clauses (SCCs)

The 2021 EU SCCs (Commission Implementing Decision (EU) 2021/914) are now the primary mechanism for transfers from EU/EEA to non-adequate countries. The UK uses the UK IDTA or the UK Addendum to the EU SCCs.

### EU-US Data Privacy Framework

In effect since July 10, 2023. Self-certifying US importers may receive EU personal data. UK Extension effective October 12, 2023; Swiss Extension effective September 15, 2024. Check participant status at <https://www.dataprivacyframework.gov/list>.

### Adequacy decisions

Countries currently recognised by the European Commission as providing adequate protection: Andorra, Argentina, Canada (commercial organisations), Faroe Islands, Guernsey, Isle of Man, Israel, Japan (private-sector organisations), Jersey, New Zealand, Republic of Korea, Switzerland, United Kingdom, Uruguay, USA (via DPF only).

---

## Sources

- [GDPR — official text](https://gdpr-info.eu/)
- [ICO — UK GDPR guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/)
- [CNIL guidance](https://www.cnil.fr/en)
- [EDPB guidelines](https://edpb.europa.eu/)
- [FDPIC — Switzerland](https://www.edoeb.admin.ch/)
- [ANPD — Brazil](https://www.gov.br/anpd/)
- [OPC — Canada](https://www.priv.gc.ca/)
- [Commission d'accès à l'information du Québec](https://www.cai.gouv.qc.ca/)
- [OAIC — Australia](https://www.oaic.gov.au/)
- [PPC — Japan](https://www.ppc.go.jp/en/)
- [PIPC — South Korea](https://www.pipc.go.kr/eng/)
- [CAC — China](https://www.cac.gov.cn/)
- [Information Regulator — South Africa](https://inforegulator.org.za/)
- [UAE Data Office](https://www.tdra.gov.ae/)
- [SDAIA — Saudi Arabia](https://sdaia.gov.sa/)
- [European Data Privacy Framework](https://www.dataprivacyframework.gov/)
