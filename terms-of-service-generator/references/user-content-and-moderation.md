# User content and moderation reference

If the product hosts, stores, or transmits content created by users — text, images, video, audio, files, comments — three legal regimes apply: U.S. Section 230 (which protects you from liability for user content), the DMCA (copyright; see `dmca.md`), and the EU DSA + UK Online Safety Act (which impose affirmative obligations).

Load this reference whenever the user product accepts any user-contributed content.

---

## 1. Section 230 — the foundation of the US internet

47 U.S.C. § 230 — the "Twenty-Six Words That Created the Internet":

> "No provider or user of an interactive computer service shall be treated as the publisher or speaker of any information provided by another information content provider."

Plus § 230(c)(2):

> "[Good Samaritan]" — protects providers from liability for **voluntary good-faith moderation** of content the provider considers obscene, lewd, lascivious, filthy, excessively violent, harassing, or otherwise objectionable.

**Practical effect:** the OSP is not legally responsible for what users post, AND the OSP can moderate without thereby becoming responsible. This is why platforms can host UGC at scale.

### What Section 230 does NOT protect

- **Federal criminal liability** (e.g., FOSTA-SESTA carved out sex-trafficking liability)
- **Intellectual-property claims** (DMCA is the framework for copyright; trademark and other IP claims are not preempted)
- **Electronic Communications Privacy Act** violations
- **Conduct that makes the OSP an "information content provider"** itself (e.g., materially contributing to the unlawful content)
- **Promises the OSP makes** (contract claims) — a ToS that promises "we will remove harassment within 24 hours" can be enforced

### What this means for the ToS

The ToS should:
- Reserve broad moderation discretion (so § 230(c)(2) Good Samaritan protection applies)
- Not promise specific moderation outcomes that could create contractual obligations
- Disclaim responsibility for user content (master template § 6.4)
- Acknowledge the OSP does not pre-screen all content

---

## 2. Content licenses — what you need

When users submit content, you need a license to:
- Host it on your infrastructure
- Display it to whoever the user shared it with
- Reformat it as needed (resizing, transcoding, backup)
- Cache and CDN it
- Provide it as part of derivative product features (search, recommendations, AI training — see below)

**The 2026 best-practice license** (master template § 6.2):
- **Worldwide** — you're a cloud service
- **Non-exclusive** — user can still use their content elsewhere
- **Royalty-free** — you don't pay them
- **Sublicensable** — to your service providers (AWS, CDNs, etc.)
- **Transferable** — to a successor in a business sale
- **Solely** for operating, providing, developing, and improving the service AND complying with law

**Limit scope.** Don't grant yourself a license for "any purpose including training AI models and marketing" — that's overbroad and FTC § 5 / EU AI Act risk. If you want to use UGC for training, get **separate consent** (a checkbox, an opt-in flow).

The master template § 6.2 gives the limited license, with an optional separate § 6.2 carve-out for marketing use with express permission.

### Sublicense to other users

If the platform lets the user share content with other users (e.g., posting a public photo, sending a DM), the license must extend to "the audiences you select." Master template handles this.

---

## 3. EU Digital Services Act (DSA) — obligations as of 2024+

The DSA applies to:
- **Intermediary services** — hosting providers, very broadly defined
- **Online platforms** — allow users to share content with others (most consumer apps with UGC)
- **VLOPs / VLOSEs** — Very Large Online Platforms and Search Engines (>45M EU users) — additional obligations

### Core obligations for ALL platforms (relevant to ToS):

1. **Terms and conditions transparency** (Art. 14)
   - Clear, plain language explaining restrictions on what users can upload
   - The grounds for content moderation
   - Information about complaint-handling and out-of-court dispute resolution
   - For platforms predominantly used by minors: terms in a way comprehensible to minors
   - Notify users of significant changes

2. **Statement of reasons** (Art. 17)
   - When you remove, disable access to, demote, or otherwise restrict user content, **provide a clear statement of reasons** to the affected user
   - Explain: the legal basis or ToS basis; how the decision was made (human, automated, or both); whether the decision is appealable
   - Submit each decision to the **DSA Transparency Database** (the EU's public log)

3. **Notice-and-action mechanism** (Art. 16)
   - Allow any individual or entity to notify you of allegedly illegal content
   - Provide an easily accessible mechanism
   - Process notices in a "timely, non-arbitrary, objective" manner

4. **Internal complaint-handling system** (Art. 20)
   - Users whose content was restricted (or who reported content that wasn't restricted) must have an internal appeal mechanism, free of charge, easily accessible for at least 6 months
   - Decisions must be reviewed by qualified persons (not solely automated)

5. **Out-of-court dispute settlement** (Art. 21)
   - Users may use certified ODR bodies; you're not required to participate but should facilitate

6. **Trusted flaggers** (Art. 22)
   - Process notices from certified trusted flaggers with priority

7. **Suspension** (Art. 23)
   - Issue prior warnings before suspending users for frequent illegal-content posting

### Additional obligations:
- **Transparency reports** at least annually (Art. 15) — content-moderation actions, automated tools, etc.
- **Notification of suspected criminal offence** involving threat to life or safety (Art. 18)
- **Protection of minors** (Art. 28) — high level of privacy and safety by default; no behavioural advertising based on profiling using personal data of minors

### Penalties: up to 6% of annual global revenue.

### Master template support:
- § 6 (User content) discloses moderation
- § 16 (Notice-and-action / DSA) — explains the EU notice mechanism, statement-of-reasons procedure, internal complaint system, trusted flagger contact

> Sources: [EU Digital Services Act (Regulation 2022/2065)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32022R2065); [European Commission — The Digital Services Act](https://digital-strategy.ec.europa.eu/en/policies/digital-services-act); [Inside Privacy — Digital Services Act's Impact on Terms of Service](https://www.insideprivacy.com/digital-services-act/digital-services-acts-impact-on-terms-of-service/).

---

## 4. UK Online Safety Act 2023

The UK Online Safety Act applies to any service with significant UK users. Key compliance pillars:

1. **Illegal content** — risk assessment, takedown duties, reporting tools, transparency
2. **Children's safety** (if "likely to be accessed by children") — age verification, content controls, default-restrictive settings
3. **Adult user empowerment** (largest platforms) — tools to control exposure to legal-but-harmful content
4. **Fraudulent advertising** (largest platforms)
5. **Reporting and complaints** mechanisms

Penalties: up to 10% of global revenue or £18M (whichever is higher).

For consumer apps with UK users:
- Conduct illegal-content risk assessment
- Build reporting tools and complaints procedures
- ToS should describe these procedures (the master template's § 16 covers EU DSA; add a UK-specific subsection if UK users are material)

> Source: [Online Safety Act 2023 (UK)](https://www.legislation.gov.uk/ukpga/2023/50/contents).

---

## 5. Moderation framework — what to say in the ToS

The ToS should reserve broad moderation discretion without making specific promises:

**Master template § 6.4:**
> *We do not pre-screen all user content but we **may** review, remove, or refuse content that we believe violates these Terms or applicable law. We are not obligated to monitor user content and we are not responsible for it. **You are responsible for the content you upload.***

Why this works:
- "May" not "will" — preserves discretion
- "We believe" — qualifies our judgment standard
- "Not obligated to monitor" — preserves § 230 Good Samaritan immunity
- "Not responsible" — § 230 immunity disclaimer
- "You are responsible" — pushes responsibility back to user

For EU users, add the DSA-required cross-reference to § 16 (statement-of-reasons and appeal procedures).

---

## 6. Reposting and re-uploading content

If the platform supports reposting, sharing, embedding, or re-uploading of content from other users (think: retweet, share, embed):
- The user reposting needs the original user's permission (typically built into the platform mechanics — e.g., reposting a public tweet is a use the original poster has consented to via the platform ToS)
- The ToS should be explicit about what reposting/sharing actions users implicitly consent to

---

## 7. Hate speech, harassment, CSAM — mandatory minimum

Every UGC platform's Acceptable Use clause (master template § 5) MUST prohibit:
- **CSAM** (child sexual abuse material) — federal felony to host (18 U.S.C. § 2252A); platforms have reporting obligations under 18 U.S.C. § 2258A (NCMEC reporting)
- **Threats of violence / incitement** — federal and state criminal exposure
- **Doxing** — privacy and tort exposure
- **Non-consensual intimate imagery (NCII)** — multiple states criminalise; federal SHIELD Act under consideration
- **Spam / unsolicited commercial messaging** — TCPA / CAN-SPAM exposure

Master template § 5 prohibits all of these.

---

## 8. Repeat-offender policy

Beyond the DMCA's repeat-infringer requirement, platforms should have a general repeat-violator policy:
- Track violations of the ToS Acceptable Use clause
- Apply graduated sanctions (warning, temporary suspension, permanent ban)
- For specific categories (e.g., CSAM), zero-tolerance with immediate report to NCMEC

Master template § 17 implements suspension and termination.

---

## 9. Content moderation transparency — best practice in 2026

The most thoughtful platform ToS (Apple's Communities, Meta's Community Standards, Discord's Trust & Safety, Reddit's Content Policy) now include:
- A separate **Community Guidelines** / **Acceptable Use Policy** document
- A **transparency report** published at least annually
- An **appeal flow** with timelines and decision-maker information

The skill should:
- Default to incorporating Acceptable Use into the ToS (master template § 5)
- Recommend the user publish a separate, longer Community Guidelines document for platforms with significant UGC volume
- For EU users, comply with DSA's annual transparency reporting requirement

---

## 10. Mandatory ToS clauses for any UGC platform

- [ ] **User-content license to OSP** (master template § 6.2)
- [ ] **User representations and warranties** about content rights (master template § 6.3)
- [ ] **Moderation discretion** clause (master template § 6.4)
- [ ] **Acceptable Use** prohibiting CSAM, harassment, IP infringement, etc. (master template § 5)
- [ ] **DMCA process** (master template § 15)
- [ ] **EU DSA notice-and-action procedure** (master template § 16)
- [ ] **Suspension and termination** mechanism (master template § 17)
- [ ] **Repeat-violator policy** (master template § 15.3 for DMCA; § 17 for general)

---

## 11. Pre-flight checklist for UGC platforms

For any UGC platform, include in CHECKLIST.md:

- [ ] **Register DMCA designated agent** — see `dmca.md`
- [ ] **Build a notice-and-action mechanism** (EU DSA Art. 16) — a form or email accessible to anyone, with clear acknowledgment and processing timelines
- [ ] **Build a statement-of-reasons template** for content moderation decisions (EU DSA Art. 17)
- [ ] **Build an internal complaint-handling system** for users whose content was restricted (EU DSA Art. 20)
- [ ] **Submit moderation decisions to the DSA Transparency Database** (Art. 24) if you have EU users
- [ ] **Conduct UK Online Safety Act risk assessment** if UK users are material
- [ ] **Set up a CSAM reporting channel** with NCMEC for US users
- [ ] **Publish an annual transparency report** with content-moderation statistics
- [ ] **Document your moderation criteria** (separate from but consistent with the ToS Acceptable Use clause)
- [ ] **Train moderators** on the procedures the ToS describes

---

## Sources

- [47 U.S.C. § 230](https://www.law.cornell.edu/uscode/text/47/230)
- [EU Digital Services Act (Regulation 2022/2065)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32022R2065)
- [Online Safety Act 2023 (UK)](https://www.legislation.gov.uk/ukpga/2023/50/contents)
- [European Commission — DSA Transparency](https://digital-strategy.ec.europa.eu/en/policies/dsa-brings-transparency)
- [Stanford CIS — Section 230 Primer](https://cyberlaw.stanford.edu/our-work/topics/section-230)
- [FOSTA-SESTA (Allow States and Victims to Fight Online Sex Trafficking Act of 2017)](https://www.congress.gov/bill/115th-congress/house-bill/1865)
- [18 U.S.C. § 2258A (NCMEC reporting)](https://www.law.cornell.edu/uscode/text/18/2258A)
