# AI content reference

If the product uses generative AI in any user-facing way, the Terms of Service must address: who owns inputs and outputs, what happens to training data, how to disclaim accuracy, what uses are prohibited, and how the EU AI Act and emerging US state AI laws affect operations.

Load this reference at Phase 5 of the workflow whenever the product offers AI generation, summarisation, translation, transcription, search, chat, image/audio/video generation, code generation, or any LLM-powered feature.

---

## 1. The four foundational decisions

Every AI-product ToS must answer:

### 1.1 Who owns the user's inputs?

**Industry standard (OpenAI, Anthropic, Google Vertex, Mistral, Canva):** the user owns their inputs. The provider receives only the license needed to operate the service.

The skill should default to this — user owns inputs, with a license to the developer to operate the service and (separately, with consent) to improve it.

### 1.2 Who owns the outputs?

**Industry standard:** the user owns the outputs, to the extent ownership is available under applicable law.

**Important nuance:** as of 2026, the U.S. Copyright Office position is that **purely AI-generated content is not copyrightable** (see *Thaler v. Perlmutter*, 387 F. Supp. 3d 558 (D.D.C. 2023), and the Office's guidance from March 2023). Outputs created with substantial human authorship are copyrightable. The ToS should:
- Grant the user ownership of outputs (as a contractual matter)
- Make no representation that the outputs are or are not copyrightable
- Note that the user is responsible for compliance with applicable copyright law when using outputs

The skill's master template § 10.2 implements this.

### 1.3 Are user inputs used to train models?

**Best-in-class default (OpenAI API, Anthropic API):** **no training on customer inputs without express opt-in**. Both providers have contractual zero-retention or no-training defaults for paid API customers.

Worst-in-class examples (frequently litigated): X (Grok), some image-generation tools — opt-in by default, often opaque.

**Skill recommendation:** default to **no training without opt-in**, with a separate clause if the user wants to allow training-with-incentives (e.g., free tier in exchange for training rights). Disclose the AI provider's own policy clearly.

### 1.4 What are the prohibited uses?

The EU AI Act (Regulation 2024/1689), state laws, FTC enforcement, and platform-rule cascades from OpenAI and Anthropic create a baseline of prohibited AI uses that every consumer AI product should disclaim. See § 6 below.

---

## 2. The AI section — what must be in it

Master template § 10 implements an AI section with these subsections:

- **10.1** What the AI features do — specific to the product
- **10.2** Ownership of inputs and outputs (with the copyright-uncertainty caveat)
- **10.3** No training on inputs without consent
- **10.4** Accuracy disclaimer (the "hallucinations" warning) — **bold ALLCAPS for visibility**
- **10.5** Prohibited uses
- **10.6** Watermarking and provenance
- **10.7** Right to limit (rate limits, content filters, suspension)

For products that use AI for medical, legal, financial, or psychological advice, add additional disclaimers (master template § 10.5 prohibits these uses except with meaningful human review).

---

## 3. The accuracy disclaimer — why it matters

AI outputs frequently:
- **Hallucinate** — produce confident-sounding inaccuracies
- Reflect **training data biases**
- Produce **inappropriate content** despite safety filters
- **Reference real people inaccurately** (defamation risk)
- **Recite copyrighted training data verbatim** (infringement risk)

The accuracy disclaimer:
1. Warns the user the output may be wrong
2. Shifts the burden to the user to evaluate outputs
3. Disclaims professional-advice substitution
4. Is necessary for FTC § 5 protection if marketed AI is less accurate than implied

Master template § 10.4 includes this in ALLCAPS for visibility — this is one of the few places ALLCAPS is appropriate (mirroring the language conventions in EULAs for warranties and liability limits).

---

## 4. Output license — who can use what

There are two licensing decisions:

### 4.1 What the user can do with outputs

Default: anything the user could lawfully do with their own work — including commercial use, modification, distribution. Some providers limit outputs to non-commercial use; this is increasingly rare and not recommended for consumer products.

The skill defaults to: user owns outputs and can use them for any lawful purpose.

### 4.2 What the developer can do with outputs

The developer needs limited rights:
- To operate the service (caching, delivery)
- To respond to abuse complaints
- To debug and improve the service

The developer **should not** claim a right to use the user's outputs (or inputs) for any purpose beyond operating the service. The X/Grok 2026 change (claiming a worldwide royalty-free license to all user content including AI prompts) is the anti-pattern.

---

## 5. Training data — the four positions

| Position | Description | Industry examples |
|---|---|---|
| **No training, period** | Provider commits not to use user data for model training, ever | OpenAI API zero-retention, Anthropic API, AWS Bedrock |
| **No training without opt-in** | Default off; user can opt in (sometimes for benefits like free tier) | OpenAI ChatGPT (Settings → Data Controls), Anthropic Claude |
| **Opt-in by default, opt-out available** | User can disable training | Google Gemini, some others |
| **Training by default, no opt-out** | Training is part of the deal | X / Grok (post-2026), some free tools |

**For a B2C consumer app:** default to "no training without opt-in" — match user expectations and reduce regulatory exposure (EU AI Act, FTC § 5).

**For a B2B SaaS:** default to "no training, period" — enterprise customers will not accept otherwise.

The master template § 10.3 implements the "no training without opt-in" default.

---

## 6. Prohibited uses — the EU AI Act floor

The EU AI Act (Regulation 2024/1689) — fully applicable from August 2, 2026 — prohibits certain AI uses outright. The ToS should incorporate these by reference, both because (a) using your product to do prohibited things creates liability for you and (b) it shows good-faith compliance.

### EU AI Act § 5 — outright prohibited AI practices

1. **Subliminal techniques** beyond a person's consciousness that materially distort behavior in a manner likely to cause harm
2. **Exploitation of vulnerabilities** of specific groups due to age, disability, or socio-economic status
3. **Social scoring** by public authorities (and increasingly extended to private actors)
4. **Real-time remote biometric identification** in publicly accessible spaces for law enforcement (with limited exceptions)
5. **Predictive policing** based solely on profiling
6. **Untargeted scraping of facial images** from the internet or CCTV to create or expand facial recognition databases
7. **Emotion recognition** in workplaces and educational institutions
8. **Biometric categorization** to infer race, political opinions, religion, sexual orientation
9. **AI systems classifying natural persons as likely to commit crimes** based solely on profiling or personality traits

### High-risk uses requiring impact assessments

The Act lists other "high-risk" applications (employment screening, credit scoring, healthcare, education, law enforcement) that require formal impact assessments and risk-management systems. The ToS should prohibit users from deploying the product for these high-risk uses without their own compliance program.

### Master template § 10.5 implements

A prohibited-uses list that incorporates the EU AI Act prohibitions (especially biometric identification, social scoring) plus US-style prohibitions (CSAM, election manipulation, defamation, impersonation).

> Source: [EU AI Act — Regulation (EU) 2024/1689](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689).

---

## 7. Provenance and watermarking

The **EU AI Act Article 50** requires providers of AI systems generating synthetic content (images, audio, video, text) to mark outputs as artificially generated in a machine-readable format. Compliance includes:

- **C2PA (Content Credentials)** — industry-standard provenance metadata
- **Visible watermarks** — useful for users
- **Invisible watermarks** — useful for downstream detection

The ToS should:
- Notify the user that provenance signals may be added
- Prohibit the user from removing/altering the signals
- Decline responsibility if the user removes them (master template § 10.6)

---

## 8. Liability for AI outputs

The current state of AI-output liability:

- **Defamation:** *Walters v. OpenAI* (Georgia, 2024) dismissed; *Mark Walters v. OpenAI* clarified that hallucinations against public figures don't easily reach actual-malice standard. But **private figures may have a stronger claim** — and a clear disclaimer in the ToS helps.
- **Copyright infringement of training data:** *Authors Guild v. OpenAI*, *NYT v. OpenAI*, *Getty Images v. Stability AI* — these are ongoing. **For products using third-party AI providers, contractually push training-data liability to the provider** (most provider DPAs include indemnification for IP claims arising from outputs that result from training-data infringement, though scope varies).
- **Product liability** for AI-driven decisions: emerging area. The ToS should be explicit that the user is responsible for the use of outputs in consequential decisions (master template § 10.4–10.5).

---

## 9. The new state AI laws — what's coming

As of 2026, several U.S. states have enacted or are considering AI-specific legislation:

- **California SB 1047 (Frontier AI safety)** — vetoed 2024; iteration likely
- **California AB 2013 (AI training data transparency)** — effective 2026; requires public disclosure of training-data sources
- **California AB 3030 (AI in healthcare)** — effective Jan 1, 2025; requires disclosure when AI is used to generate healthcare communications
- **Colorado AI Act (CAIA)** — effective Feb 1, 2026; comprehensive obligations for developers and deployers of "high-risk" AI systems
- **Illinois HB 3773 (employment AI)** — effective Jan 1, 2026
- **Texas TRAIGA** — passed 2025; comprehensive AI governance

For products with multi-state US users, the **Colorado AI Act** is the most comprehensive and serves as a useful floor. Key requirements:
- Disclosure to consumers when interacting with AI
- Disclosure of "high-risk" uses (employment, credit, education, insurance, housing, government services, healthcare, legal services)
- Impact assessments for high-risk systems
- Right to appeal AI-driven decisions

---

## 10. Disclosure of AI use to users

In addition to the ToS, **at the point of AI use**:
- **EU DSA Art. 14** requires platforms to indicate when content is generated or manipulated by AI
- **EU AI Act Art. 50** requires individuals interacting with chatbots to be informed they are interacting with an AI system
- **California SB 1001 (bots disclosure)** — bots must self-identify in commercial contexts

The skill's recommendation: the AI feature's UI should disclose AI use (e.g., "This response was generated by AI"), and the ToS should reinforce.

---

## 11. The 8 most common AI-ToS mistakes

1. **Claiming a broader license to user inputs than needed.** "Worldwide royalty-free perpetual license for any purpose including training" is the X anti-pattern. Limit to operate-the-service.
2. **Not addressing output ownership at all.** Leaves it ambiguous; encourages disputes.
3. **No accuracy disclaimer.** Foundational; the foundation for everything else.
4. **No prohibited-uses list.** Lets bad actors blame you for their misuse.
5. **Promising training will not occur, when the provider's actual default differs.** Match what the provider actually does.
6. **Forgetting the EU AI Act Article 50 disclosure.** For chatbots, image-generation, etc., users must know they are interacting with AI.
7. **No carve-out for the EU AI Act prohibited uses.** Lets the user blame you for using your product for biometric identification, social scoring, etc.
8. **No watermarking discussion.** The EU AI Act will require it; build the ToS clause now.

---

## 12. ToS clauses checklist for any AI product

- [ ] § 10.1 — What the AI features do (specific to product)
- [ ] § 10.2 — Ownership: user owns inputs and outputs (with copyright uncertainty caveat)
- [ ] § 10.3 — Training opt-in (and provider commitments)
- [ ] § 10.4 — Accuracy disclaimer (ALLCAPS)
- [ ] § 10.5 — Prohibited uses (EU AI Act + US standards)
- [ ] § 10.6 — Watermarking / provenance
- [ ] § 10.7 — Right to limit (rate limits, content filters)
- [ ] Section 5 (Acceptable Use) cross-reference to § 10.5
- [ ] Section 18 (Disclaimers) — AI is "as is", no warranty of accuracy

---

## 13. Pre-flight checklist for AI products

For any AI feature, include in CHECKLIST.md:

- [ ] **Configure provider zero-retention / no-training defaults** — verify with the provider's API admin
- [ ] **Build the in-UI AI disclosure** ("This was generated by AI") for EU AI Act Art. 50 compliance
- [ ] **Build the training opt-in toggle** if you plan to offer it
- [ ] **Implement watermarking** (C2PA or proprietary) for generated images/audio/video
- [ ] **Build a flagging / reporting flow** for harmful or abusive outputs
- [ ] **Document your provider DPAs** including indemnification scope
- [ ] **Calendar EU AI Act effective dates** — Aug 2, 2026 for prohibited practices
- [ ] **Calendar state AI law effective dates** — esp. Colorado AI Act (Feb 1, 2026), California AB 2013 (training data transparency), Texas TRAIGA

---

## Sources

- [OpenAI Terms of Use](https://openai.com/policies/row-terms-of-use/)
- [Anthropic Terms of Service](https://www.anthropic.com/legal/consumer-terms)
- [EU AI Act — Regulation (EU) 2024/1689](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689)
- [U.S. Copyright Office — AI policy guidance (2023)](https://www.copyright.gov/ai/)
- *Thaler v. Perlmutter*, 387 F. Supp. 3d 558 (D.D.C. 2023)
- [Colorado AI Act (SB 24-205)](https://leg.colorado.gov/bills/sb24-205)
- [California AB 2013 (AI training data transparency)](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202320240AB2013)
- [Canva — AI Product Terms](https://www.canva.com/policies/ai-product-terms/)
- [xAI — Terms of Service](https://x.ai/legal/terms-of-service)
- [Terms.Law — AI Terms of Service Generator (2025)](https://terms.law/2025/02/07/ai-terms-of-service-generator/)
- [Terms of Service Lawyer — Terms of Service for AI Products: 2026](https://toslawyer.com/terms-of-service-for-ai-products-what-your-agreement-must-include-in-2026/)
