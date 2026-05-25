# Consumer protection reference

The federal and state consumer-protection landscape shapes what a ToS can promise, what it can disclaim, and what it must disclose. This reference catalogues the regimes that apply to most consumer apps.

Load this reference at Phase 7 when special-feature triggers come up, and at Phase 8 when drafting disclaimers / warranties / liability limits.

---

## 1. FTC Act § 5 — the federal floor

15 U.S.C. § 45(a): "Unfair or deceptive acts or practices in or affecting commerce" are unlawful.

- **Deceptive:** material representation / omission / practice that is likely to mislead a reasonable consumer
- **Unfair:** causes or is likely to cause substantial injury to consumers, not reasonably avoidable, not outweighed by benefits

The FTC interprets this broadly. Major enforcement actions affecting consumer-app ToS:

- **Amazon (Prime, 2025)** — $2.5B settlement for "dark pattern" enrollment + multi-step cancellation
- **Adobe (DOJ referral, 2024)** — hidden auto-renewal fees
- **Uber (April 2025 complaint)** — Uber One auto-renewal and cancellation
- **LA Fitness (August 2025 complaint)** — opaque cancellation
- **BetterHelp (2023)** — privacy promises that didn't match data flows
- **Epic Games (2022)** — $245M for dark-pattern cancellation in Fortnite

**Takeaway:** every promise in the ToS is enforceable under § 5. Don't promise what the product doesn't deliver. If the cancellation flow has friction, the ToS shouldn't claim it's frictionless.

---

## 2. State UDAP / "little FTC Act" statutes

Every state has a Unfair and Deceptive Acts and Practices (UDAP) statute that mirrors FTC § 5 at the state level. Notable:

- **California — Unfair Competition Law (Bus. & Prof. Code § 17200)** + **CLRA (Civ. Code § 1750)** — private right of action; statutory damages; attorneys' fees
- **Massachusetts — Chapter 93A** — treble damages for willful violations
- **New York — GBL § 349 / § 350** — broad consumer protection
- **Illinois — ICFA (815 ILCS 505)** — consumer fraud
- **Florida — FDUTPA** — broad and frequently litigated

UDAP claims often piggyback on FTC § 5 theories. A ToS that complies with FTC § 5 (and ROSCA for subscriptions, and DMCA for UGC) is generally UDAP-defensible.

---

## 3. Magnuson-Moss Warranty Act

15 U.S.C. §§ 2301–2312. Applies to **written warranties on consumer products**. Most software/apps don't fall under M-M directly (software is rarely a "consumer product" in the M-M sense), but the **disclaimer-of-implied-warranties limits** are worth knowing:

- If a product carries a written warranty, implied warranties cannot be disclaimed for the duration of the written warranty
- "As is" disclaimers are limited

For most consumer apps offered "as is" without an express warranty, M-M doesn't bite. The ToS's general warranty disclaimer (master template § 18) is enforceable.

---

## 4. State warranty law

UCC Article 2 (sales of goods) generally doesn't apply to software/services. But state-specific statutes affect what you can disclaim:

- **California Song-Beverly Consumer Warranty Act** — disclaimers can't override implied warranty of merchantability for consumer goods sold in CA
- **EU Consumer Sales Directive** — minimum 2-year guarantee of conformity for goods (including digital content); cannot be contracted away

For digital services, master template § 18 disclaims warranties to the maximum extent permitted by law and explicitly preserves what cannot be disclaimed.

---

## 5. CAN-SPAM Act — email marketing

15 U.S.C. §§ 7701 et seq. (and FTC implementing rules). Applies to commercial email.

Required:
- **Accurate header information** — "From", "To", "Reply-To" must not be misleading
- **Accurate subject line** — must reflect content
- **Identification as advertising** — clear and conspicuous (unless prior consent / EBR exists)
- **Postal address** of sender
- **Functional unsubscribe** — must be honored within 10 business days; recipient cannot be required to pay or provide more than email address

**The ToS should reflect** how marketing emails work (master template § 7.5 references unsubscribe; the privacy policy contains the detail).

---

## 6. TCPA — texts and calls

47 U.S.C. § 227. Applies to:
- **Marketing texts (SMS/MMS)** — prior express written consent required
- **Auto-dialed calls** — prior express consent (express written for marketing)
- **Prerecorded calls** — prior express written consent

Statutory damages: **$500–$1,500 per violation** (per text/call). Class actions are common and large.

For app ToS:
- Don't promise marketing SMS without explicit opt-in flow
- If you offer SMS notifications, distinguish transactional (account verification, security alerts, ordered services) from marketing
- The opt-in language must be clear, conspicuous, and not buried in the ToS

---

## 7. State Pen Register / Wiretap laws — session replay, recording

Some session-replay implementations have been targeted by plaintiffs' counsel under state two-party-consent recording laws:

**Two-party consent states for wire/electronic communications:**
California, Connecticut, Delaware, Florida, Hawaii (with caveats), Illinois, Maryland, Massachusetts, Michigan, Montana, Nevada, New Hampshire, Oregon, Pennsylvania, Vermont, Washington

**Implication:**
- Audio/video recording features need consent
- Session-replay tools (FullStory, Hotjar) that capture form inputs or other user-supplied content have been challenged as wiretapping
- The ToS should disclose any recording / session-replay
- Mask form inputs in session-replay deployments
- For voice/video calls in the app, require two-party consent

---

## 8. State biometric privacy laws

If the product uses biometric identifiers (face, voice, fingerprint, etc. that leave the device):

- **Illinois BIPA (740 ILCS 14)** — written consent + retention schedule + $1,000–$5,000 per violation
- **Texas CUBI (Bus. & Com. Code § 503.001)** — notice + consent; deletion within 1 year of purpose ending
- **Washington (Wash. Rev. Code § 19.375)** — notice before enrollment

For most consumer apps, **on-device biometric authentication (Face ID, Touch ID)** is exempt — the biometric data never leaves the device. But any feature that sends biometric data off-device (KYC, face matching for identity verification, voice prints for fraud detection) triggers these statutes.

If applicable, the ToS should include a biometric-information section and (for IL) a BIPA-compliant written-release clause.

---

## 9. Children's online laws — see the privacy-policy-generator skill

COPPA, FERPA, CIPA, the UK Children's Code, California AADC, and other children's laws affect the **privacy policy** more than the ToS. But the ToS should:
- Set the minimum age (in § 3.1 — typically 13 for US, 16 for EU)
- If the product is directed to children, comply with Apple Kids Category rules (no third-party tracking, no behavioral ads)
- If users may be between the minimum age and 18, address parental consent

---

## 10. Special-product regimes — when extra ToS clauses are needed

| Product type | Regime | ToS implication |
|---|---|---|
| Health / wellness | FDA (medical-device), HIPAA (if covered) | Medical-disclaimer clause; "not medical advice" language |
| Financial / banking / fintech | GLBA, state money-transmitter, SEC if securities | Disclaim investment advice; consumer-protection-friendly arbitration; specific licensing disclosures |
| Gambling / contests / sweepstakes | State lottery and contest laws | Eligibility, official rules, no purchase necessary, prize disclosures, alternative method of entry |
| Cryptocurrency / web3 | Howey securities test, state money-transmitter | Disclaim investment advice; risk disclosures |
| Education K-12 | FERPA, COPPA, SOPIPA | School-specific terms; data-use restrictions |
| Telehealth | State telemedicine laws | Provider licensing disclosures; controlled-substance limits |
| Adult content / 18+ | TX/UT/LA/AR/MS age-verification | Age-verification mechanism + disclosure |
| Lottery / sweepstakes | State registration | "No purchase necessary" alternative entry |
| Loyalty programs | CCPA § 1798.125 (financial incentive notice) | Privacy-policy detail; cross-reference in ToS |

---

## 11. Common consumer-law mistakes in ToS

1. **"All disclaimers and limitations are absolute"** without preserving the consumer-law exceptions. Master template § 18, § 19 use "to the maximum extent permitted by applicable law" — the safe formulation.
2. **Loser-pays attorneys' fees clause**. Many states' UDAP statutes prohibit one-sided fee provisions in consumer contracts.
3. **One-year SOL shortening**. Many states prohibit SOL shortening in consumer contracts (e.g., MA, FL, CA).
4. **Free-trial conversion without clear notice**. ROSCA + CA ARL.
5. **"Cancel any time" + actually requiring phone call**. FTC dark-patterns enforcement.
6. **Sub-licensing user content for any purpose**. Overbroad; § 5 / state UDAP exposure.
7. **Forum selection that's burdensome**. Voidable under many state laws.
8. **Class waiver without severability for waiver itself**. Drafting flaw — master template § 24 handles correctly.
9. **No carve-out for sexual-assault claims**. EFASASHA (9 U.S.C. § 401–402) carves these out from pre-dispute arbitration. Include the carve-out (see `arbitration-and-disputes.md`).
10. **Updates to material terms without affirmative consent**. EU/UK consumer law often invalidates unilateral material amendments.

---

## 12. Pre-flight checklist for consumer compliance

For any consumer-facing app, include in CHECKLIST.md:

- [ ] **Map every promise** in the ToS to actual product behavior — if any mismatch, fix the product OR the ToS before launch
- [ ] **Audit the cancellation flow** end-to-end against the ToS § 7
- [ ] **Audit marketing-email opt-in** — confirm CAN-SPAM compliance (sender info, unsubscribe, accurate headers)
- [ ] **Audit marketing-SMS opt-in** — confirm TCPA prior-express-written-consent
- [ ] **Audit any voice/video/screen recording feature** for two-party-consent state compliance
- [ ] **Audit any biometric feature** for BIPA/CUBI compliance
- [ ] **If health/financial/gambling/crypto:** ensure specialised disclaimers are present
- [ ] **For EU/UK users:** confirm 14-day withdrawal right is implemented
- [ ] **Train support staff** on the ToS-described procedures (DMCA, cancellation, refunds, account deletion)
- [ ] **Calendar a periodic review** (at least annually, plus any time pricing or features change)

---

## Sources

- [15 U.S.C. § 45 — FTC Act § 5](https://www.law.cornell.edu/uscode/text/15/45)
- [15 U.S.C. §§ 8401–8405 — ROSCA](https://www.law.cornell.edu/uscode/text/15/chapter-110)
- [15 U.S.C. §§ 2301–2312 — Magnuson-Moss Warranty Act](https://www.law.cornell.edu/uscode/text/15/chapter-50)
- [15 U.S.C. §§ 7701–7713 — CAN-SPAM](https://www.law.cornell.edu/uscode/text/15/chapter-103)
- [47 U.S.C. § 227 — TCPA](https://www.law.cornell.edu/uscode/text/47/227)
- [Cal. Bus. & Prof. Code § 17200 — UCL](https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?lawCode=BPC&division=7.&title=&part=2.&chapter=5.)
- [Cal. Civ. Code § 1750 — CLRA](https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?lawCode=CIV&division=3.&title=1.5.&part=4.)
- [Mass. Gen. Laws c. 93A](https://malegislature.gov/laws/generallaws/parti/titlexv/chapter93a)
- [9 U.S.C. §§ 401–402 — EFASASHA](https://www.law.cornell.edu/uscode/text/9/chapter-4)
- [FTC — Amazon Prime case (2025)](https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-secures-payment-and-relief-record-25-billion-deceptive-amazon-prime-enrollment)
