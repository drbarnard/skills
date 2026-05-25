# International consumer-law reference

If the product is offered outside the U.S., several jurisdictions impose mandatory consumer protections that **override** any conflicting ToS provision. Failing to carve these out can void the entire ToS (or just the offending clause) in the affected jurisdiction.

Load this reference at Phase 7 / Phase 8 when generating for an internationally-available product.

---

## 1. EU + EEA — the mandatory floor

### EU Consumer Rights Directive (2011/83/EU)

Applies to distance and off-premises consumer contracts. Mandates:
- **14-day right of withdrawal** for distance contracts (services, digital content)
- **Pre-contractual information** disclosure (price, delivery, payment, complaint procedures)
- **Confirmation of contract** in writing or durable medium
- **No surcharge** for using a payment method beyond the trader's cost
- **No pre-ticked boxes** for extras

For digital content (apps, downloads, streaming): the 14-day withdrawal right does NOT apply if the user expressly consents to immediate delivery AND acknowledges that they lose the withdrawal right by doing so. Practical effect: every digital product gets a click-through at purchase that includes this language. The master template § 9 handles this.

### EU Unfair Terms Directive (93/13/EEC)

Pre-formulated standard terms in B2C contracts are subject to fairness review. Any term that:
- Was not individually negotiated, AND
- Causes a significant imbalance in the parties' rights to the consumer's detriment, AND
- Is contrary to good faith

…is **NOT BINDING** on the consumer.

Particularly suspect terms:
- Liability exclusions for personal injury, gross negligence, willful misconduct
- Excessive damages
- One-sided arbitration / forum-selection clauses
- Unilateral right to modify terms
- Loser-pays attorneys' fees clauses
- Forfeitures
- Conclusive evidence clauses

**Practical effect:** EU consumer ToS clauses must be drafted carefully. Pre-dispute arbitration against consumers is generally found unfair under this Directive — see `arbitration-and-disputes.md`. Master template § 23.3 carves out EEA/UK/Swiss consumers.

### EU consumer ToS musts

- **Choice of law** — cannot deprive consumers of mandatory consumer-protection laws of their habitual residence (Rome I Regulation Art. 6)
- **Choice of forum** — consumers can sue in the courts of their habitual residence (Brussels I Recast Art. 18); cannot be contractually restricted
- **14-day withdrawal right** disclosed (subject to digital-content waiver)
- **Out-of-court dispute resolution** — disclose EU ODR platform (<https://ec.europa.eu/consumers/odr/>)
- **Pricing** — include taxes, fees, delivery costs upfront
- **Notice of material changes** — at least 30 days for changes, with right to cancel

### Master template support
- § 9 (Refunds) handles 14-day withdrawal
- § 21 (Governing law) preserves mandatory consumer-protection law
- § 23.3 (Arbitration carve-outs) carves out EEA/UK/Swiss consumers
- § 31 (Notice to EEA/UK/Swiss) addresses Brussels I Recast and ODR

> Sources: [EU Consumer Rights Directive 2011/83/EU](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32011L0083); [EU Unfair Terms Directive 93/13/EEC](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:31993L0013); [Brussels I Recast Regulation 1215/2012](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32012R1215); [Rome I Regulation 593/2008](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32008R0593).

---

## 2. United Kingdom — Consumer Rights Act 2015 + related

The UK Consumer Rights Act 2015 (CRA) consolidates consumer law for sales of goods, services, and digital content. Key points:

- **Digital content must be of satisfactory quality, fit for purpose, and as described**
- If digital content is faulty, consumer has the right to a repair, replacement, or price reduction
- **Unfair terms** (Pt 2 of the CRA) — similar to the EU Unfair Terms Directive; UK courts enforce against one-sided clauses
- **14-day withdrawal right** under the Consumer Contracts (Information, Cancellation and Additional Charges) Regulations 2013

The UK Online Safety Act 2023 adds further obligations for platforms with UK users (see `user-content-and-moderation.md`).

**ToS implications:**
- Same carve-outs as EU
- Customers can sue in UK courts; ToS cannot restrict
- UK-specific complaints route: ICO for privacy, Trading Standards / CMA for consumer protection

---

## 3. Switzerland — revFADP + Swiss Consumer Protection

- **Revised Federal Act on Data Protection (revFADP)** — privacy
- Swiss courts apply consumer-protection rules similarly to EU, though Switzerland is not in the EU
- Arbitration is more permissive than EU; pre-dispute arbitration against Swiss consumers is sometimes enforceable but often requires the consumer to have meaningful notice and the option to opt out

Master template carve-outs treat Switzerland similarly to EEA/UK.

---

## 4. Canada — federal + provincial framework

### Federal — Competition Act, Consumer Packaging and Labeling Act
- Federal consumer protection is narrower; most consumer protection happens at the provincial level

### Provincial Consumer Protection Acts

Most provinces have comprehensive Consumer Protection Acts:

- **Ontario — Consumer Protection Act, 2002 (CPA)** — strong online-transaction protections; required disclosures; cancellation rights; class-action friendly
- **Quebec — Consumer Protection Act + Loi 25** — among the strictest in Canada; in-French requirement (Charter of the French Language); mandatory arbitration generally void in consumer contracts under Art. 11.1 of the CPA
- **British Columbia — Business Practices and Consumer Protection Act**
- **Alberta — Consumer Protection Act**

### Quebec specifics:
- **Mandatory arbitration clauses are generally unenforceable** against Quebec consumers (Civ. Code § 1623; CPA Art. 11.1) for "consumer" contracts
- **French-language requirement** — if the consumer is in Quebec, contract terms must be presented in French (Charter of the French Language)
- **Loi 25** — privacy (covered in privacy-policy-generator skill)

**ToS implications:**
- Carve out Quebec consumers from arbitration (similar to EU/UK carve-out)
- If significant Quebec user base, provide French-translated ToS
- Honour provincial Consumer Protection Acts (refund rights, cancellation rights)

### Master template § 32 addresses Canada including Quebec.

> Sources: [Ontario Consumer Protection Act, 2002](https://www.ontario.ca/laws/statute/02c30); [Quebec Consumer Protection Act](https://www.legisquebec.gouv.qc.ca/en/document/cs/P-40.1).

---

## 5. Australia — Australian Consumer Law (ACL)

Sched. 2 of the Competition and Consumer Act 2010 (Cth). Key features:

- **Consumer guarantees** (s. 60–62) — services must be supplied with due care and skill, fit for purpose, and within a reasonable time. **CANNOT be contracted away.**
- **Misleading or deceptive conduct** (s. 18) — broad prohibition; "no misleading conduct" obligation
- **Unfair contract terms** (Pt 2-3) — standard-form contracts with consumers; unfair terms are void
- **Pyramid selling, multi-level marketing** — prohibited

Master template § 32 (Notice to other jurisdictions) addresses Australia. The standard formula: "To the extent that consumer guarantees under the ACL apply and cannot be excluded, nothing in these Terms is intended to exclude, restrict, or modify those guarantees. Where ACL allows us to limit liability for failure of a non-major consumer guarantee, we limit liability to (at our option) re-supply of the service, payment of the cost of re-supply, or refund."

> Source: [Australian Consumer Law](https://www.accc.gov.au/business/business-rights-and-protections/australian-consumer-law).

---

## 6. New Zealand — Consumer Guarantees Act 1993 + Fair Trading Act

Similar in shape to Australian ACL. Standard NZ consumer-guarantees formula in the ToS (master template § 32).

---

## 7. Brazil — CDC + LGPD

- **Code of Consumer Defense (Law No. 8.078/1990, the "CDC")** — broad consumer-protection regime
- **LGPD (Law No. 13.709/2018)** — privacy
- Brazilian consumers can sue in the courts of their domicile; pre-dispute arbitration against consumers is generally unenforceable
- Consumer Code of Defense applies even when the ToS specifies foreign law

Master template § 32 addresses Brazil.

---

## 8. India — Consumer Protection Act, 2019 + DPDPA

- **Consumer Protection Act, 2019** — broad consumer protection including e-commerce rules
- **Digital Personal Data Protection Act, 2023** — privacy (DPDPA)
- **Information Technology Act** — intermediary liability framework
- Pre-dispute arbitration is generally enforceable in India but consumer-court forum is also available

Master template § 32 addresses India.

---

## 9. Japan — Consumer Contract Act + APPI

- **Consumer Contract Act (消費者契約法)** — voids unfair consumer contract terms
- **APPI** — privacy
- Japanese consumers can usually choose Japan as forum

---

## 10. South Korea — Consumer Contract Act + PIPA

Similar shape. Master template § 32 acknowledges.

---

## 11. Mainland China — PIPL + special hosting rules

For products with mainland-China users:
- **PIPL** — privacy
- **Special hosting rules** — certain categories of data must be hosted in China
- **Cybersecurity Law** — separate framework
- Foreign ToS choice-of-law often disregarded; Chinese consumer-protection applies

Most consumer apps don't serve mainland China directly. If you do, get specialist counsel.

---

## 12. UAE + Saudi Arabia — emerging consumer-protection frameworks

- **UAE Federal Decree-Law No. 15 of 2020 (Consumer Protection Law)** + **PDPL** (privacy)
- **Saudi PDPL** + **e-commerce regulations**

Master template § 32 mentions these but does not include detailed provisions; specialist counsel for material operations in either jurisdiction.

---

## 13. Standard international clause patterns

The master template uses these standard patterns:

### § 21 — Governing Law preservation
> *If you are a **consumer** resident in the European Economic Area, the United Kingdom, or Switzerland, this choice-of-law clause does not deprive you of the protections of the **mandatory consumer-protection laws of your country of residence**.*

### § 23.3 — Arbitration carve-out
> *EEA, UK, and Swiss consumers are not bound by the arbitration agreement; their Disputes are heard in the courts of their country of residence under the mandatory consumer-protection laws of that country.*

### § 31 — Notice to EEA/UK/Swiss
Detailed disclosure of 14-day right, ODR, mandatory consumer law primacy, notice of material changes.

### § 32 — Notice to other jurisdictions
Per-jurisdiction acknowledgments: Canada, Australia, NZ, Brazil, India, Japan, South Korea.

---

## 14. The 5 most common international ToS mistakes

1. **Single mandatory arbitration clause for all users.** Voids in EU, UK, Switzerland, Quebec, Brazil, etc.
2. **Single governing-law clause that overrides consumer-protection laws.** Rome I Art. 6 protects EU consumers regardless; same for many other jurisdictions.
3. **English-only ToS for Quebec users.** Charter of the French Language requires French.
4. **Forgetting the ODR / out-of-court dispute resolution disclosure** for EU users.
5. **Saying "as is, no warranties" without preserving Australian consumer guarantees** that can't be excluded.

---

## 15. Pre-flight checklist for international products

For any product with non-US users, include in CHECKLIST.md:

- [ ] **Carve out EU/EEA/UK/Swiss/Quebec consumers** from arbitration (master template § 23.3 + § 31)
- [ ] **Implement the 14-day withdrawal right** for EU/UK users (with express-immediate-delivery waiver if applicable)
- [ ] **Add ODR platform link** for EU users (<https://ec.europa.eu/consumers/odr/>)
- [ ] **Preserve mandatory consumer-protection law** in choice-of-law (master template § 21)
- [ ] **If material Quebec user base:** provide French-translated ToS
- [ ] **For Australia/NZ users:** preserve consumer guarantees
- [ ] **Calendar a multi-jurisdiction review** annually as consumer laws evolve
- [ ] **Have local counsel review** for any jurisdiction representing > 10% of user base or revenue

---

## Sources

- [EU Consumer Rights Directive 2011/83/EU](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32011L0083)
- [EU Unfair Terms Directive 93/13/EEC](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:31993L0013)
- [Brussels I Recast Regulation 1215/2012](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32012R1215)
- [UK Consumer Rights Act 2015](https://www.legislation.gov.uk/ukpga/2015/15/contents)
- [UK Online Safety Act 2023](https://www.legislation.gov.uk/ukpga/2023/50/contents)
- [Australian Consumer Law](https://www.accc.gov.au/business/business-rights-and-protections/australian-consumer-law)
- [Ontario Consumer Protection Act, 2002](https://www.ontario.ca/laws/statute/02c30)
- [Quebec Consumer Protection Act](https://www.legisquebec.gouv.qc.ca/en/document/cs/P-40.1)
- [Brazilian Code of Consumer Defense (CDC)](https://www.planalto.gov.br/ccivil_03/leis/l8078compilado.htm)
- [Indian Consumer Protection Act, 2019](https://consumeraffairs.nic.in/sites/default/files/CP%20Act%202019.pdf)
- [European Commission ODR Platform](https://ec.europa.eu/consumers/odr/)
