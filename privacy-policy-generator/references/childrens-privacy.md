# Children's privacy reference

Children's privacy gets its own reference because:
1. It is the area of greatest enforcement risk (TikTok $170M, Epic Games $275M, Microsoft Xbox $20M, Musical.ly, YouTube $170M, Amazon Alexa $25M, Microsoft Teams Edu, BetterHelp's family-counseling product, etc.)
2. The 2025 COPPA Rule amendments substantially expanded what the privacy notice must contain
3. Multiple jurisdictions (US states, UK, EU, India, Brazil) have layered, sometimes-conflicting children's rules
4. Apple's Kids Category and Google Play Designed for Families add platform-specific rules on top

Load this reference if **any** of the following are true:
- The app is directed to children under 13
- The app is "likely to be accessed by" children under 13 (mixed-audience test)
- The app is "likely to be accessed by" minors under 18 (UK / CA AADC test)
- The user wants California < 16 opt-in / India < 18 parental consent / Brazil < 12 children's rules
- The app is in Apple's Kids Category or Google Play's Families program
- The app collects from K-12 schools (FERPA, COPPA-via-school-consent, SOPIPA)

---

## US — COPPA (Children's Online Privacy Protection Act)

### Statutory framework
- **Statute:** 15 U.S.C. §§ 6501–6506
- **Rule:** 16 C.F.R. Part 312 (the "COPPA Rule")
- **Regulator:** Federal Trade Commission
- **2025 amendments:** FTC published amendments in 88 Fed. Reg. (April 22, 2025); **effective June 23, 2025**; **compliance required by April 22, 2026**. These are the first substantive amendments since 2013.

### Who's covered
- "Operators" of websites or online services **directed to children under 13**, OR
- Operators of mixed-audience sites/services that have **actual knowledge** they are collecting personal information from a child under 13

### "Personal information" under COPPA (as amended 2025)
Expanded definition includes:
1. First and last name
2. Home or other physical address (including street name + city or town)
3. Online contact information (email, IM identifier, screen name acting as contact info, video chat identifier)
4. Telephone number
5. Social Security number
6. **Biometric identifiers** (added 2025) — fingerprints, handprints, retina patterns, iris patterns, genetic data including DNA sequence, voiceprints, gait patterns, facial templates, faceprints
7. **Government-issued identifiers** (added 2025) — birth certificate numbers, state ID card numbers, passport numbers
8. Persistent identifier that can be used to recognise a user over time and across different sites (cookie, IP, device ID, IDFA, AAID, customer number in a cookie)
9. A photograph, video, or audio file that contains a child's image or voice
10. Geolocation information sufficient to identify street name and city/town
11. Information concerning the child or parents that the operator collects online from the child and combines with one of the above

### What the COPPA privacy notice must contain — 16 C.F.R. § 312.4(d)

Notice on the website/online service must include:
1. The name, address, telephone number, and email address of **all operators** collecting or maintaining personal information from children (or a primary operator's contact information for handling parental inquiries on behalf of the others)
2. A description of:
   - What information the operator collects from children
   - Whether the operator collects personal information passively
   - How the operator uses the information
   - Whether the operator discloses personal information to third parties — and if so, the identities of those third parties, the purpose, **whether the information will be made publicly available**, and (added 2025) **the categories of recipients and the purposes for each disclosure**
3. A statement that the parent has the right to:
   - **Review** the personal information collected
   - **Direct deletion** of the personal information
   - **Refuse further collection or use**
   - **Consent to the collection and use** of the child's personal information without consenting to disclosure to third parties (added 2025 — this is the new "decoupled consent" requirement)
4. (Added 2025) The operator's **data retention policy** — purposes for collection, business need for retention, and timeline for deletion. **The retention policy must be in writing and published in the privacy notice.**
5. (Added 2025) The specific **internal operations** that require persistent identifiers and the safeguards in place
6. (Added 2025) Description of any **audio file** collection — including how the operator collects, uses, and **immediately deletes** the audio after responding to the request

### Direct notice to parents
In addition to the website notice, a direct notice must be given to parents before collecting personal information, explaining:
- That the operator has collected the parent's online contact information from the child to obtain parental consent
- That the operator's collection, use, or disclosure of the child's personal information requires parental consent
- The information collected, the use, and the disclosure practices
- That parents can review, delete, and refuse further collection
- **How to provide consent** (with link to the privacy notice)

### Verifiable Parental Consent methods — 16 C.F.R. § 312.5(b)

Approved methods:
- Signed consent form returned by postal mail, fax, or electronic scan
- **Credit/debit card or other online payment system** that provides notification of each separate transaction to the primary account holder
- Toll-free telephone number staffed by trained personnel
- Video conference with trained personnel
- **Government ID verification** (knowledge-based or photo-comparison)
- **Face-matching** to a photo ID (added 2023)
- For internal use only (when there is no disclosure or contact with the child): the "email plus" mechanism (email confirmation + follow-up via mail/phone/delayed email)
- (Added 2025) Any **acceptable verification mechanism approved by an FTC Safe Harbor** program

### Safe Harbor programs
Operators may rely on a Safe Harbor program. Currently approved: **kidSAFE, ESRB, PRIVO, iKeepSafe, TRUSTe (TrustArc), Aristotle International**.

### Data retention (added 2025)
- Must retain personal information from children only for as long as **reasonably necessary to fulfill the specific purpose** for which the data was collected
- Must publish a **written retention policy** in the privacy notice
- Cannot retain indefinitely

### Third-party advertising / disclosure (added 2025)
- **Separate verifiable parental consent** required for disclosing children's personal information for targeted advertising or other purposes not integral to the service
- Parents must be able to consent to collection/use without consenting to disclosure to third parties

### Mixed audience (clarified 2025)
- Mixed-audience operators must collect age (or use equivalent means) **before** collecting personal information
- If a visitor identifies as under 13, COPPA applies to that visitor
- For visitors not identified as under 13, the service is not "directed to children" for purposes of COPPA's collection rules

### Penalties
Up to **$53,088 per violation** (adjusted annually) under § 5 of the FTC Act.

### 2024-2025 COPPA enforcement examples
- **TikTok (2019, $5.7M)** — collected from under-13s without parental consent on musical.ly
- **TikTok (2024 referral to DOJ)** — alleged repeat violations after the consent decree
- **Epic Games (2022, $275M)** — Fortnite collected from under-13s without consent
- **Microsoft Xbox (2023, $20M)** — collected from kids without parental consent, retained beyond stated period
- **NGL Labs (2024)** — collected from minors; product directed to children
- **YouTube/Google (2019, $170M)** — collected via cookies on child-directed channels

### Drop-in clauses

If the app is directed to children:

> *Children's Privacy (COPPA). [PRODUCT_NAME] is directed to children under 13 and we comply with the Children's Online Privacy Protection Act (COPPA). We collect the following personal information from children: [LIST]. We use this information only to: [LIST]. We do not disclose children's personal information to third parties except: [LIST — or "we do not disclose children's personal information to third parties"].*
>
> *Parents' rights. As a parent or guardian, you have the right to review your child's personal information, to delete it, to refuse further collection or use, and to consent to the collection and use of your child's personal information without consenting to its disclosure to third parties. To exercise these rights, contact [CHILDRENS_PRIVACY_CONTACT].*
>
> *We obtain verifiable parental consent before collecting personal information from a child, using [VPC METHOD]. We require this before any data collection.*
>
> *Retention. We retain children's personal information only as long as reasonably necessary to fulfill the specific purpose for which we collected it. Specifically: [DETAILS]. Our complete written retention policy is: [LINK or text].*

If the app is **not** directed to children but you want to make a clean disclaimer:

> *Children's Privacy. [PRODUCT_NAME] is not directed to children under 13, and we do not knowingly collect personal information from children under 13. If you believe we have collected personal information from a child under 13, please contact us at [PRIVACY_CONTACT_EMAIL] and we will delete the information promptly.*

If the app might be accessed by minors 13-18:

> *Users between 13 and 18. We do not knowingly process the personal information of users below the applicable digital age of consent in their jurisdiction (13 in the US, 16 in many EU member states, 18 in India and Brazil for some categories) without verifiable parental consent. California residents under 16 may not have their personal information sold or shared without affirmative authorisation — see [Section 19](#19-notice-to-california-residents).*

---

## California — CCPA/CPRA opt-in for minors

Cal. Civ. Code § 1798.120(c):
- For consumers **between 13 and 15**, sale or sharing of personal information requires **affirmative authorisation** from the consumer.
- For consumers **under 13**, sale or sharing requires **affirmative authorisation from the parent or guardian**.
- A business must take **reasonable steps to determine** the consumer's age if the business has actual knowledge.

Required policy clause (already in master template § 19.5):

> *We do not knowingly sell or share the personal information of consumers under 16 without affirmative authorisation (from the consumer themselves if 13-15, or from a parent/guardian if under 13).*

---

## California — Age Appropriate Design Code Act (AB 2273)

Cal. Civ. Code § 1798.99.28 et seq. Passed 2022. Status: **partially enjoined by Ninth Circuit in NetChoice v. Bonta (2024); some provisions remain enforceable**. Track its status before relying.

When applicable, requirements include:
- DPIA for any feature "likely to be accessed by children" under 18
- Default highest-privacy settings for child users
- Plain-language privacy info appropriate to the child's age
- No "dark patterns"
- No detrimental use of children's personal information

---

## UK — Age Appropriate Design Code (the "Children's Code")

Issued by the ICO under § 123 DPA 2018. Mandatory since September 2, 2021. Applies to any online service "likely to be accessed by children" under 18 in the UK.

### 15 standards
1. Best interests of the child
2. Data Protection Impact Assessments
3. Age appropriate application
4. Transparency
5. Detrimental use of data
6. Policies and community standards
7. Default settings
8. Data minimisation
9. Data sharing
10. Geolocation
11. Parental controls
12. Profiling
13. Nudge techniques
14. Connected toys and devices
15. Online tools

### Privacy notice implication
Provide privacy information in concise, intelligible, age-appropriate language. For very young users, consider video / icon-based explainers.

---

## EU — GDPR Articles 8 + 12, recital 38

- **Art. 8(1):** child consent for information society services applies between **16 and 13** depending on the member state. Default 16; member states may lower to 13. Below the age, processing requires parental consent.
- **Art. 12(1):** information should be provided in plain language, especially when targeted at children.

National age of consent:
- 13: UK, Denmark, Estonia, Latvia, Malta, Portugal, Sweden, Finland (the digital consent age — under 13 always needs parental consent)
- 14: Austria, Bulgaria, Cyprus, Italy, Lithuania, Spain
- 15: Czech Republic, France, Greece, Slovenia
- 16: Belgium, Croatia, Germany, Hungary, Ireland, Luxembourg, the Netherlands, Poland, Romania, Slovakia (the EU default)

If your app processes EU users' data, you must handle the lowest applicable age for the member states where you have users.

---

## EU — Digital Services Act (DSA)

Effective February 17, 2024 (for all services). Sets baseline child-protection obligations including no targeted advertising based on profiling using personal information of minors.

---

## Apple — Kids Category (Guideline 5.1.4)

Apps in Apple's Kids Category:
- **No third-party analytics or third-party advertising** (with limited exceptions for contextual ads)
- Must comply with applicable children's privacy laws (COPPA + others)
- Must use a neutral age screen if age-gating
- Must have a parents' gate before linking out, prompting for IAP, or external communications
- Must provide a privacy policy compliant with COPPA's notice requirements

---

## Google Play — Designed for Families program

- Must comply with COPPA + applicable laws
- May use only [self-certified Ads SDKs](https://support.google.com/googleplay/android-developer/answer/9889902) that meet Families program requirements
- Must specify the target age range
- Must not include behavioural advertising for children
- Must comply with Google Play's Families Policy
- Privacy policy must comply with COPPA notice requirements

---

## India — DPDPA child protections

Section 9 of the DPDPA, 2023:
- **Verifiable parental consent** required before processing the personal data of a child (defined as under 18)
- **Prohibition** on tracking, behavioural monitoring, or targeted advertising directed at children
- Exemptions are limited and require notification

---

## Brazil — LGPD Article 14

- Processing of personal data of children (under 12) requires the **specific and prominent consent** by at least one of the parents or legal guardians
- Personal data of children may be collected without consent only when collection is necessary for contact with parents or in protection of life
- Information about processing must be provided in simple language, taking into account the physical, motor, perceptive, sensorial, intellectual, and mental characteristics of the user

---

## China — PIPL Article 31

- Personal information of minors under 14 = **sensitive personal information**, requiring **separate consent** from a parent or other guardian
- Operators must establish **special personal information processing rules** for minors

---

## Edtech — FERPA + SOPIPA

### FERPA (Family Educational Rights and Privacy Act, 20 U.S.C. § 1232g)
Applies to educational agencies/institutions receiving federal funds. School can share data with a vendor as a "school official with legitimate educational interest" — the vendor must:
- Perform a service the school would otherwise use employees for
- Be under direct control of the school
- Use the PII only for authorised purposes
- Not redisclose PII without consent

Vendors covered by FERPA cannot use student PII for marketing or to build a personal profile beyond the educational purpose.

### SOPIPA (California Student Online Personal Information Protection Act, Cal. Bus. & Prof. Code § 22584)
Applies to operators of K-12 online services that the operator has actual knowledge are used for K-12 purposes. Prohibits:
- Targeted advertising based on student data
- Using student data to build a non-educational profile
- Selling student information
- Disclosing student information without parental consent

### Student Privacy Pledge
Voluntary commitment signed by major edtech vendors — useful to reference.

---

## Drop-in: "We are not a kids app, but..."

Many apps want to declare they're not for kids while still being responsible. Use:

> *Children's privacy. [PRODUCT_NAME] is not designed for or directed to children under [AGE_LIMIT — 13 in the US, 16 in the EU, 18 in India and other jurisdictions]. We do not knowingly collect personal information from children below the applicable age of digital consent. If you become aware that a child has provided us with personal information, please contact us at [PRIVACY_CONTACT_EMAIL] and we will take steps to delete it. We comply with the Children's Online Privacy Protection Act (COPPA), GDPR Article 8, the UK Age Appropriate Design Code, and applicable children's privacy laws in other jurisdictions.*

---

## Sources

- [16 C.F.R. Part 312 — COPPA Rule](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-312)
- [FTC — Final Amendments to COPPA Rule (April 2025)](https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-finalizes-changes-childrens-privacy-rule-limiting-companies-ability-monetize-kids-data)
- [Securiti — FTC's 2025 COPPA Final Rule Amendments](https://securiti.ai/ftc-coppa-final-rule-amendments/)
- [ICO — Age Appropriate Design Code](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/age-appropriate-design-a-code-of-practice-for-online-services/)
- [California AADC — Cal. Civ. Code § 1798.99.28](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202120220AB2273)
- [Apple App Store Review Guideline 5.1.4 — Kids Category](https://developer.apple.com/app-store/review/guidelines/#kids-category)
- [Google Play Families policy](https://support.google.com/googleplay/android-developer/answer/9893335)
- [DPDPA, India](https://www.meity.gov.in/data-protection-framework)
- [LGPD, Brazil](https://www.gov.br/anpd/)
