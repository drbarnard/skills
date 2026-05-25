# US privacy laws reference

For each US state and federal regime, this reference provides:
1. The legal citation and effective date
2. Who's covered (thresholds / scope)
3. **What the privacy policy must say** (specific required disclosures)
4. The consumer's rights (and how the policy must offer to honor them)
5. Drop-in clause language for the master template

Load this reference at Phase 5 (jurisdiction selection) and Phase 7 (generation) of the workflow.

---

## Federal regimes

### FTC Act § 5 — "deceptive" privacy practices

The FTC enforces against businesses whose actual practices diverge from what their privacy policy says. **Every claim in a privacy policy is enforceable as a representation under § 5.** Notable enforcement: Facebook ($5B 2019 order), Google ($170M 2019 + $93M 2023), TikTok ($170M 2019), Epic Games ($275M 2022), BetterHelp ($7.8M 2023), GoodRx ($1.5M 2023), Premom ($100k 2023). The lesson: **say what you do, do what you say.**

### COPPA — Children's Online Privacy Protection Act
- See [`childrens-privacy.md`](childrens-privacy.md) — handled separately because it requires its own dedicated treatment, both in the operator's privacy notice and in a direct notice to parents.

### HIPAA — Health Insurance Portability and Accountability Act
- 45 C.F.R. Parts 160 and 164.
- Applies only to "covered entities" (healthcare providers, health plans, clearinghouses) and their "business associates."
- If your app handles Protected Health Information (PHI) for a covered entity, you need a Business Associate Agreement. The privacy policy should disclose the HIPAA relationship.
- Note: many "wellness" and "health" apps are NOT covered by HIPAA but still face state health-data laws (Washington MHMDA, CMIA in California, etc.).

### GLBA — Gramm-Leach-Bliley Act
- 15 U.S.C. § 6801 et seq.
- Applies to financial institutions. Requires an annual privacy notice to customers explaining categories of NPI collected, shared, and how to opt out of certain sharing.
- If your app handles financial account data outside of payment processing, GLBA may apply.

### FERPA — Family Educational Rights and Privacy Act
- 20 U.S.C. § 1232g.
- Applies to schools receiving federal funding and their vendors. Edtech apps often process FERPA-covered "education records" — disclose this relationship.

### VPPA — Video Privacy Protection Act
- 18 U.S.C. § 2710.
- Requires opt-in consent before disclosing a consumer's video-viewing history to third parties. Class actions targeting publishers using Meta Pixel / TikTok Pixel on video pages have proliferated.
- If your app contains video and you share viewing data with ad networks, disclose and obtain consent.

### TCPA — Telephone Consumer Protection Act
- 47 U.S.C. § 227.
- Prior express written consent required for marketing texts and pre-recorded calls. Statutory damages $500–$1,500 per violation.

### CAN-SPAM Act
- 15 U.S.C. § 7701 et seq.
- Email marketing rules: no false headers, accurate subject lines, opt-out link, postal address.

### Wiretap Act / ECPA
- 18 U.S.C. § 2510 et seq.
- Federal: one-party consent. Many states: two-party (or all-party) consent. Affects call recording, video conferencing recording, session-replay tools.

---

## State comprehensive privacy laws

### California — CCPA (as amended by CPRA)
- **Cite:** Cal. Civ. Code §§ 1798.100–1798.199.100; regulations at Cal. Code Regs. tit. 11 §§ 7000–7304.
- **Effective:** CCPA Jan. 1, 2020; CPRA amendments Jan. 1, 2023.
- **Scope:** For-profit businesses doing business in California that (a) have gross revenue > $25M, OR (b) buy/sell/share personal information of ≥ 100,000 consumers or households, OR (c) derive ≥ 50% revenue from selling/sharing personal information.
- **Enforced by:** California Attorney General + California Privacy Protection Agency (CPPA).

#### What the privacy policy MUST contain (§ 1798.130(a)(5)):

1. A description of consumers' rights under §§ 1798.100, 1798.105, 1798.106, 1798.110, 1798.115, 1798.120, 1798.121, 1798.125, and 1798.130, and **two or more designated methods for submitting requests** (one of which must be a toll-free phone number if you do business primarily offline; online-only businesses may use email only).
2. **For the preceding 12 months:**
   - The **categories of personal information** collected (by reference to § 1798.140(v) enumerated categories — see master template § 19.1)
   - The **categories of sources** from which the information was collected
   - The **business or commercial purposes** for collecting, selling, or sharing the information
   - The **categories of third parties** with whom the business shares personal information
   - For each category, the **categories of personal information sold or shared** (or, if not, a statement saying so), and the categories of third parties to which it was sold or shared
   - For each category, the **categories of personal information disclosed for a business purpose** (or, if not, a statement saying so)
3. An explanation that consumers have the **right to opt out** of the sale or sharing and the **right to limit** the use of sensitive personal information.
4. Specific disclosures regarding **sensitive personal information**: the categories collected, the purposes, and whether sold or shared.
5. The **retention period** for each category (or the criteria used to determine the period) — § 1798.100(a)(3).
6. Whether the business has **actual knowledge** that it sells or shares the personal information of consumers under 16 (and if so, the affirmative-authorisation process).

#### Required links (§ 1798.135)

- **"Do Not Sell or Share My Personal Information"** link — clear and conspicuous, on the homepage and within the policy.
- **"Limit the Use of My Sensitive Personal Information"** link — if you use SPI beyond the permitted purposes.
- Alternative: a single combined link titled **"Your Privacy Choices"** with an opt-out icon, that goes to a page where the user can exercise both rights.

#### GPC honor obligation

The CPPA requires honoring **Global Privacy Control** as a valid opt-out signal — both from logged-in and from unauthenticated users (the latter via the browser/device).

#### Sensitive personal information (§ 1798.140(ae))

Categories: government-issued identifiers (SSN, driver's license, state ID, passport); financial account + access code; precise geolocation; racial or ethnic origin, religious or philosophical beliefs, union membership; contents of mail, email, and text messages where the business is not the intended recipient; genetic data; biometric information used to uniquely identify; personal information concerning health; personal information concerning sex life or sexual orientation.

#### Categories of personal information (§ 1798.140(v))

A — Identifiers; B — § 1798.80(e) (Customer Records Act); C — Protected classification characteristics; D — Commercial information; E — Biometric information; F — Internet/electronic network activity; G — Geolocation data; H — Sensory data; I — Professional / employment-related; J — Education information (non-public); K — Inferences.

#### Drop-in clause

Use master template § 19.

---

### California — CalOPPA (Cal. Bus. & Prof. Code §§ 22575–22579)

**Still in force.** Applies to **any commercial website or online service that collects PII from California residents** — far broader than CCPA. Required disclosures:
- The **categories of PII collected**
- The **categories of third parties** with whom the operator may share PII
- A description of the **process by which the consumer can review and request changes**, if available
- The **effective date**, and a description of how the operator will **notify consumers of material changes**
- How the operator **responds to Do Not Track signals** or other mechanisms allowing the consumer to indicate they do not want to be tracked
- Whether **third parties may collect PII** about an individual consumer's online activities over time and across different sites when a consumer uses the operator's site or service

The privacy policy must be **conspicuously posted**, with the word "Privacy" in the link text.

CalOPPA does not require an opt-out, but it does require the DNT disclosure — even a "we do not respond to DNT signals" statement satisfies the rule.

---

### California — "Shine the Light" (Cal. Civ. Code § 1798.83)

If you share California residents' personal information with third parties for those third parties' direct-marketing purposes, you must either:
1. Provide California residents an annual notice listing the categories of information shared and the third parties' contact info, OR
2. Adopt a policy of not sharing personal information for third-party direct marketing without the consumer's prior consent, and post a privacy notice describing how a California resident can request the categories of personal information shared (this is the easier compliance path).

Required policy clause:

> *California Residents — "Shine the Light" Notice: California Civil Code § 1798.83 entitles California residents to request information about disclosures of personal information to third parties for the third parties' direct marketing purposes. To make such a request, please email [PRIVACY_CONTACT_EMAIL] with the subject "California Shine the Light Request."*

---

### Virginia — VCDPA
- **Cite:** Va. Code § 59.1-575 et seq.
- **Effective:** January 1, 2023.
- **Scope:** Persons that conduct business in VA or produce products/services targeted to VA residents AND control/process the personal data of ≥ 100,000 consumers OR control/process the personal data of ≥ 25,000 consumers and derive ≥ 50% of gross revenue from sale.

#### Required privacy notice contents (§ 59.1-578):
1. The **categories of personal data** processed
2. The **purposes** for processing
3. How consumers may **exercise their rights**, including the appeals process
4. The categories of personal data the controller **shares with third parties**, if any
5. The **categories of third parties** with whom data is shared, if any

#### Consumer rights:
- Confirm whether processing is occurring + access (§ 59.1-577(A)(1))
- Correct inaccuracies (A)(2)
- Delete personal data (A)(3)
- Portability (A)(4)
- Opt out of: targeted advertising, sale of personal data, profiling in furtherance of decisions producing legal or similarly significant effects (A)(5)

#### Sensitive data:
Requires **opt-in consent** for processing sensitive data (race, ethnicity, religion, mental/physical health diagnosis, sexual orientation, citizenship/immigration status, genetic/biometric data for unique identification, child data, precise geolocation).

#### Appeal:
Must provide a process for appealing a denied request within 60 days; respond within 60 days.

---

### Colorado — CPA
- **Cite:** Colo. Rev. Stat. § 6-1-1301 et seq.; Regulations at 4 CCR 904-3.
- **Effective:** July 1, 2023.
- **Scope:** Controllers conducting business in CO or producing products targeted to CO residents AND processing the personal data of ≥ 100,000 consumers OR ≥ 25,000 consumers and deriving any revenue from sale of personal data.

#### Privacy notice (§ 6-1-1308(1)):
Same general categories as VCDPA. Also:
- Must explain the categories of personal data **sold to third parties** and **the categories of third parties to whom the data is sold**
- Must explain how consumers may opt out of: targeted advertising, sale, profiling for legal/similar significant effects
- Must explain how consumers may exercise the **right to appeal**
- Must explain the controller's data retention practices

#### UOOM honor:
Colorado requires honor of **Universal Opt-Out Mechanisms** (UOOM) — including GPC — since July 1, 2024 (per CO AG approved list). The privacy notice must explain how the controller responds to UOOM signals.

#### DPIAs:
Required for sale, targeted advertising, profiling with significant effects, processing of sensitive data.

---

### Connecticut — CTDPA
- **Cite:** Conn. Gen. Stat. § 42-515 et seq.
- **Effective:** July 1, 2023.
- **Scope:** Similar to VCDPA: 100k consumers, OR 25k consumers + 25% revenue from sale.

#### Privacy notice (§ 42-520):
- Categories of personal data processed
- Purposes
- How to exercise rights + appeal
- Categories of personal data shared with third parties
- Categories of third parties
- An active email address or other online mechanism for contacting the controller

#### Rights, opt-outs, UOOM:
Mirror Colorado closely. UOOM (including GPC) must be honored as of January 1, 2025.

---

### Utah — UCPA
- **Cite:** Utah Code § 13-61-101 et seq.
- **Effective:** December 31, 2023.
- **Scope:** Higher thresholds: > $25M revenue AND (100k consumers OR 25k consumers + 50% revenue from sale).
- **Less consumer-protective:** No right to correct; no opt-out of profiling; no UOOM mandate; no appeal requirement.

#### Privacy notice (§ 13-61-302):
Categories of personal data processed; purposes; how to exercise rights; categories shared with third parties; categories of third parties.

---

### Texas — TDPSA
- **Cite:** Tex. Bus. & Com. Code § 541.001 et seq.
- **Effective:** July 1, 2024.
- **Scope:** No revenue threshold — applies to any entity that conducts business in Texas or produces a product or service consumed by Texas residents (other than small businesses, as defined by the SBA), processes or engages in the sale of personal data.

#### Required notice (§ 541.102):
Same general categories as VCDPA.

#### Required additional disclosures (§ 541.102(b)):
**If you sell sensitive personal data:**
> "NOTICE: We may sell your sensitive personal data."

**If you sell biometric personal data:**
> "NOTICE: We may sell your biometric personal data."

Must be in the same location and same manner as the privacy notice.

---

### Oregon — OCPA
- **Cite:** Or. Rev. Stat. § 646A.570 et seq.
- **Effective:** July 1, 2024.
- **Scope:** ≥ 100k consumers OR 25k + 25% revenue from sale.

#### Notable:
- Consumers have the right to a list of the **specific third parties** to whom the controller has disclosed personal data (broader than other states which require only categories).
- UOOM honor from January 1, 2026.
- New 2026 child-specific rules: enhanced protections for under-16 + sale prohibition for geolocation data.

---

### Montana — MCDPA
- **Cite:** Mont. Code Ann. § 30-14-2801 et seq.
- **Effective:** October 1, 2024.
- **Scope:** ≥ 50k consumers OR 25k + 25% revenue from sale (lower thresholds than other states).
- **UOOM honor required.**

---

### Iowa — ICDPA
- **Cite:** Iowa Code § 715D.1 et seq.
- **Effective:** January 1, 2025.
- **Less consumer-protective:** No right to correct; no opt-out of profiling or targeted ads; no UOOM mandate; no appeal.

---

### Delaware — DPDPA
- **Cite:** Del. Code tit. 6 § 12D-101 et seq.
- **Effective:** January 1, 2025.
- **Scope:** 35k consumers OR 10k + 20% revenue from sale (low thresholds).
- **UOOM honor required.**
- **Sensitive data opt-in required.**

---

### New Hampshire — NHCDPA
- **Cite:** N.H. RSA ch. 507-H.
- **Effective:** January 1, 2025.
- **Scope:** 35k consumers OR 10k + 25% revenue from sale.
- **UOOM honor required.**

---

### Nebraska — NDPA
- **Cite:** Neb. Rev. Stat. § 87-1101 et seq. (Nebraska Data Privacy Act).
- **Effective:** January 1, 2025.
- **Texas-model law:** No revenue/data thresholds beyond "not a small business under SBA definition."
- **UOOM honor required.**

---

### New Jersey — NJDPA
- **Cite:** N.J. Stat. Ann. § 56:8-166.4 et seq.
- **Effective:** January 15, 2025.
- **Scope:** 100k consumers OR 25k + revenue from sale.
- **UOOM honor required by July 15, 2025.**

---

### Tennessee — TIPA
- **Cite:** Tenn. Code Ann. § 47-18-3201 et seq.
- **Effective:** July 1, 2025.
- **Affirmative defense:** Controllers that maintain a written privacy program that "reasonably conforms to the NIST privacy framework" have an affirmative defense to a TIPA claim. Note this in the policy if applicable.

---

### Minnesota — MCDPA
- **Cite:** Minn. Stat. § 325O.01 et seq.
- **Effective:** July 31, 2025.
- **Includes a unique right:** consumers have the right to **question profiling decisions** that produce legal or similarly significant effects, and to **be informed of the reasons** for the decision (broader than other states).
- **UOOM honor required.**

---

### Maryland — MODPA
- **Cite:** Md. Code Ann., Com. Law § 14-4601 et seq.
- **Effective:** October 1, 2025 (compliance from April 1, 2026).
- **Most stringent state law:** Prohibits **sale of sensitive personal data** outright. Prohibits collection or processing of sensitive data unless "strictly necessary." Strong data-minimisation rules. Strict children's-data rules. **UOOM honor required.**

---

### Indiana — INCDPA
- **Cite:** Ind. Code § 24-15-1-1 et seq.
- **Effective:** January 1, 2026.
- **Scope:** 100k consumers OR 25k + 50% revenue from sale.

---

### Kentucky — KCDPA
- **Cite:** Ky. Rev. Stat. § 367.3611 et seq.
- **Effective:** January 1, 2026.
- **Scope:** 100k consumers OR 25k + 50% revenue from sale.

---

### Rhode Island — RIDTPPA (Rhode Island Data Transparency and Privacy Protection Act)
- **Cite:** R.I. Gen. Laws § 6-48.1.
- **Effective:** January 1, 2026.
- **Notably low threshold:** 35,000 consumers OR 10,000 + 20% revenue from sale.
- **No cure period** — direct enforcement.
- **Unique requirement:** Privacy notice must identify, in detail, all categories of third parties to whom personal data is sold or shared (broader than other states).
- **Penalties up to $10k per violation.**

---

### Florida — FDBR (Florida Digital Bill of Rights)
- **Cite:** Fla. Stat. § 501.701 et seq.
- **Effective:** July 1, 2024.
- **Scope:** Very narrow — only businesses with **gross global revenue > $1 billion** AND either (a) 50% revenue from ads, (b) operates a smart speaker/voice command service, or (c) operates an app store with 250k+ apps.
- For the rare app covered, includes targeted-advertising opt-out, voice recordings, and child-specific rules.

---

### Washington — My Health My Data Act (MHMDA)
- **Cite:** Wash. Rev. Code § 19.373.010 et seq.
- **Effective:** March 31, 2024 (small businesses: June 30, 2024).
- **Scope:** Very broad — any "regulated entity" that conducts business in WA or produces products/services targeted to WA consumers, and processes "consumer health data."
- **"Consumer health data"** is broadly defined to include: physical or mental health status; medical history; medical conditions, treatments, or diagnoses; reproductive or sexual health information; **biometric data**; **precise geolocation indicating an attempt to acquire health services or supplies**; gender-affirming care information; data identifying a consumer seeking healthcare; **inferences derived from non-health information used to identify consumer health data**.

#### Requirements:
- **Separate Consumer Health Data Privacy Policy** (linked from the homepage; cannot be buried in the general privacy policy)
- **Opt-in consent** before collection
- **Separate authorisation** before sale
- **Right to withdraw consent**, right to delete, right to access
- **Geofencing prohibition** within 2,000 feet of healthcare facilities
- **Private right of action** under the Washington Consumer Protection Act

#### Policy clause (drop-in):

> *Consumer Health Data Privacy Policy (Washington My Health My Data Act). The categories of consumer health data we collect: [LIST]. The sources: [LIST]. The categories of consumer health data shared and the categories of third parties: [LIST]. To exercise rights — including the right to withdraw consent, the right to delete consumer health data, and the right to confirm what we collect — contact [PRIVACY_CONTACT_EMAIL]. We do not collect, use, or share geofencing data within 2,000 feet of any healthcare facility.*

---

### Washington — biometric data (Wash. Rev. Code § 19.375)
- Requires notice before enrolling biometric data and a limited retention period.

---

### Nevada — SB 220 (Nev. Rev. Stat. § 603A)
- Opt-out of the sale of certain "covered information." Narrower than CCPA but still a separate right.
- Must include a designated request address (email/web form) and respond within 60 days.

---

### Illinois — BIPA (Biometric Information Privacy Act)
- **Cite:** 740 ILCS 14.
- **Scope:** Anyone collecting biometric identifiers (fingerprint, voiceprint, retina/iris scan, scan of hand or face geometry) or biometric information from IL residents.
- **Required disclosure (§ 15(b)):**
  > Written notice that the biometric identifier or information is being collected or stored; the specific purpose and length of term for collection, storage, and use; written release from the data subject (§ 15(b)(3)).
- **Retention schedule** (§ 15(a)) — must be **publicly available** in the privacy policy.
- **No sale or profit** (§ 15(c)).
- **Statutory damages:** $1,000 negligent / $5,000 intentional, per violation.

#### Drop-in clause:

> *Illinois Biometric Information Privacy Act Disclosures. We collect biometric information — specifically [DESCRIBE] — for the purpose of [PURPOSE]. We retain biometric information for [RETENTION_PERIOD], or until the initial purpose has been satisfied, whichever occurs first. We use industry-standard safeguards (encryption in transit and at rest, access controls) at least equal to the safeguards we use for our other confidential information. We do not sell, lease, trade, or otherwise profit from biometric information. By using [BIOMETRIC_FEATURE], you provide written release for the collection, storage, and use of biometric information for the purpose stated above.*

### Illinois — GIPA (Genetic Information Privacy Act)
- 410 ILCS 513. Written informed consent for genetic testing/use. Similar penalties.

### Texas — CUBI (Capture or Use of Biometric Identifier)
- Tex. Bus. & Com. Code § 503.001. Notice and consent before capture; no sale; deletion within a reasonable time (1 year after the purpose ends).

---

## Universal opt-out mechanisms (UOOMs)

The following states require honoring UOOM (typically GPC):
- **California** — required for browser-based and authenticated requests
- **Colorado** — list maintained by CO AG; GPC approved
- **Connecticut** — Jan 1, 2025
- **Texas** — Jan 1, 2025
- **Oregon** — Jan 1, 2026
- **Montana** — Oct 1, 2024
- **Delaware** — Jan 1, 2025
- **New Hampshire** — Jan 1, 2025
- **Nebraska** — Jan 1, 2025
- **New Jersey** — July 15, 2025
- **Minnesota** — July 31, 2025
- **Maryland** — Oct 1, 2025

The policy should state: *"We honour the Global Privacy Control as a valid opt-out signal under California, Colorado, Connecticut, and other state laws."*

---

## Required-disclosure cheatsheet (matrix)

The master-template § 20 includes a per-state table; rebuild it as states add or amend laws.

For each state, the policy needs at minimum:
1. Categories of personal data processed
2. Purposes of processing
3. Categories shared with third parties
4. Categories of third parties
5. How to exercise rights (and appeal)
6. Retention / criteria
7. Universal opt-out / GPC handling (where required)
8. Sensitive data treatment + opt-in (where required)
9. Children's specific protections (where required)

Drop the corresponding clause from the master template for each in-scope state.

---

## Sources

- [IAPP US State Privacy Legislation Tracker](https://iapp.org/resources/article/us-state-privacy-legislation-tracker)
- [Cal. Civ. Code § 1798.100 et seq.](https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?lawCode=CIV)
- [Cal. CPPA regulations](https://cppa.ca.gov/regulations/)
- [Va. Code § 59.1-575 et seq.](https://law.lis.virginia.gov/vacodefull/title59.1/chapter53/)
- [Colo. Rev. Stat. § 6-1-1301 et seq.](https://leg.colorado.gov/)
- [Conn. Gen. Stat. § 42-515 et seq.](https://www.cga.ct.gov/)
- [Utah Code § 13-61-101 et seq.](https://le.utah.gov/)
- [Tex. Bus. & Com. Code § 541.001 et seq.](https://statutes.capitol.texas.gov/)
- [Wash. Rev. Code § 19.373.010 (MHMDA)](https://app.leg.wa.gov/RCW/default.aspx?cite=19.373)
- [740 ILCS 14 (BIPA)](https://www.ilga.gov/legislation/ilcs/ilcs3.asp?ActID=3004&ChapterID=57)
- [Husch Blackwell — US State Privacy Laws Tracker](https://www.huschblackwell.com/2024statebill)
- [MultiState — 20 State Privacy Laws in Effect in 2026](https://www.multistate.us/insider/2026/2/4/all-of-the-comprehensive-privacy-laws-that-take-effect-in-2026)
- [Baker Donelson — Privacy Laws Ring in the New Year](https://www.bakerdonelson.com/privacy-laws-ring-in-the-new-year-state-requirements-expand-across-the-us-in-2026)
