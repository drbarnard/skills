# Clause library

Drop-in, regulator-tested clause language organised by topic. Use these as building blocks when generating a ToS — adapt the bracketed placeholders to the user's specifics, never copy verbatim if a fact differs.

Load this reference at Phase 8 (generation) when you need exact language for a particular clause.

---

## Acceptance / "agreement to terms"

Use this (best practice, no implied consent):

```
These Terms of Service (the "Terms") are a binding agreement between you and
[ENTITY_LEGAL_NAME] governing your use of [PRODUCT_NAME]. By creating an account,
downloading, installing, accessing, or using the Service, you confirm that you
have read these Terms and agree to be bound by them. **If you do not agree, do
not use the Service.**

Where applicable law requires your express consent for a specific kind of
processing or feature, we ask for that consent separately and you can withdraw it
at any time.
```

Avoid:

```
By using the Service, you agree to all terms, including any future amendments
we may make at any time.
```

(Unilateral-amendment language is unenforceable in EU consumer contracts and creates US litigation risk.)

---

## Eligibility (minimum age)

US-default:

```
You must be at least 13 years old to use the Service. If you are between 13 and
18, you may use the Service only with your parent or guardian's consent.
```

EU-aware (better for worldwide):

```
You must be at least the age of digital consent in your jurisdiction (13 in the
United States; 13 to 16 in the European Economic Area depending on the member
state; 13 in the United Kingdom; 18 in India for full processing; the higher
age applicable to you under local law). If you are between the minimum age and
18, you may use the Service only with your parent or guardian's consent.
```

Kids-app:

```
[PRODUCT_NAME] is designed for children. By accepting these Terms, you (the
parent or guardian) consent to your child's use of the Service. See our Privacy
Policy for details about verifiable parental consent.
```

---

## Subscription auto-renewal — clear and conspicuous

This is the high-litigation-risk language. The master template § 7.2 uses this:

```
**YOUR SUBSCRIPTION WILL AUTOMATICALLY RENEW** at the end of each billing cycle
until you cancel. We will automatically charge the payment method you provided
[CHARGE_TIMING — e.g., "within 24 hours of the start of each new billing
cycle"] at the then-current price.

**By starting a subscription, you give us express affirmative consent to charge
you for the subscription on a recurring basis until you cancel.** You can review
the price, billing cycle, and renewal terms before purchase and at any time in
[SUBSCRIPTION_MANAGEMENT_PATH].
```

The keys to ROSCA + CA ARL + NY S-3008 compliance:
- "Automatic renewal" stated up front
- "Express affirmative consent" language tracks the statute
- Clear price, billing cycle, charge timing
- Pointer to management page

---

## Cancellation — same medium as signup

```
You can cancel at any time. **Cancellation takes effect at the end of the
then-current billing cycle**, and you keep access to paid features until that
date. We do not pro-rate for partial cycles.

To cancel:
- If you subscribed through Apple's App Store, cancel at **iOS Settings → [your
  name] → Subscriptions → [PRODUCT_NAME]**
- If you subscribed through Google Play, cancel at **Google Play app → Profile
  → Payments & subscriptions → Subscriptions → [PRODUCT_NAME]**
- If you subscribed on our website, cancel at **[WEB_CANCELLATION_URL]** or in
  **Settings → Subscription**
```

**Pre-flight check:** the cancellation flow MUST actually exist in the same medium as signup. Otherwise this clause is a deceptive practice under FTC § 5.

---

## Free trial — conversion disclosure

```
We offer a [TRIAL_LENGTH]-day free trial to new subscribers. To start the trial,
you provide payment information; we will not charge you during the trial period,
but **your subscription will automatically convert to a paid subscription at the
end of the trial unless you cancel before the trial ends.**

We will remind you by email at least 3 to 7 days before the trial ends that the
trial is about to convert and how to cancel without being charged.
```

---

## Annual reminder (CA ARL + NY S-3008)

```
For subscriptions with a renewal period of one year or more, we will send you a
reminder by email **15 to 45 days before each renewal**, reminding you of the
upcoming renewal, the price, and how to cancel.
```

---

## Price change with consent / cancel right (CA ARL + NY S-3008)

```
If we change the price of your subscription, we will notify you by email at
least 30 days before the change takes effect. The new price will not apply to
you until you have provided your express affirmative consent to the new price
*or* the change has been the subject of a notice that meets the requirements
of California Civil Code § 17602(c) and New York General Business Law § 527-a.
If you do not consent, you may cancel the subscription before the new price
takes effect and we will not charge you the new price.
```

---

## EU 14-day refund right (with express-immediate-delivery waiver)

```
If you are a consumer in the European Economic Area, the United Kingdom, or
Switzerland, you have the right to withdraw from a purchase of digital content
within **14 days** of the purchase, **unless** you have expressly consented to
immediate delivery of the digital content and acknowledged that you lose your
right of withdrawal by doing so. By purchasing a subscription or downloading
content from us, you expressly consent to immediate delivery and acknowledge
that you waive your withdrawal right for any subscription period in which the
content has already been delivered. The right of withdrawal does not apply to
digital content already delivered to you that you have already begun to access.
```

---

## User content license (best-practice 2026)

```
You retain all ownership rights in Your Content as between you and us.

You grant us a **worldwide, non-exclusive, royalty-free, sublicensable, and
transferable licence** to host, store, reproduce, transmit, display, modify (only
as necessary to operate the Service, e.g., resizing or transcoding), publicly
perform, and distribute Your Content **solely** to operate, provide, develop, and
improve the Service and to comply with applicable law.

If Your Content is shared, posted, or made public through the Service, the
licence above extends to the audiences you select.

We do not claim any ownership in Your Content.
```

---

## User content representations

```
By submitting Your Content, you represent and warrant that:

- You own Your Content or have all rights, licences, and permissions needed to
  grant the licence above
- Your Content does not infringe any third party's intellectual-property,
  privacy, publicity, or other rights
- Your Content does not violate any law, regulation, or these Terms
- You are responsible for Your Content and the consequences of submitting it
```

---

## AI accuracy disclaimer (master template § 10.4)

```
**AI OUTPUTS MAY BE WRONG, OFFENSIVE, INAPPROPRIATE, NOT REFLECT REAL PEOPLE OR
FACTS, OR OTHERWISE NOT WHAT YOU EXPECTED.** Language models and other
generative AI systems can produce **hallucinations** — text or content that
sounds plausible but is inaccurate or invented. You are responsible for
evaluating Outputs before relying on them, and **you should not use Outputs as
the sole basis for any medical, legal, financial, employment, or other
professionally-advised decision.** Outputs are not a substitute for professional
advice.

We make **no warranty** that any Output is accurate, complete, current,
non-infringing, fit for a particular purpose, or free from bias.
```

---

## AI prohibited uses

```
You must not use any AI feature to:
- Generate sexual content involving minors (CSAM)
- Generate content that defames a real person, incites violence, or facilitates
  a credible threat
- Engage in biometric identification of natural persons in a manner prohibited
  by the EU AI Act
- Engage in social scoring of natural persons in a manner prohibited by the EU
  AI Act
- Produce material to manipulate elections or interfere with democratic processes
- Generate medical, legal, financial, or psychological advice that the recipient
  may reasonably rely on without professional review
- Make consequential decisions about individuals (employment, credit, housing,
  insurance, healthcare access) without meaningful human review
- Train a competing AI model
- Produce content designed to harass, intimidate, or impersonate another person
- Misrepresent Outputs as having been created by a human in contexts where that
  misrepresentation would deceive a reasonable person
```

---

## Disclaimer of warranties (universal)

```
**THE SERVICE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY
KIND. TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, WE DISCLAIM ALL
WARRANTIES, EXPRESS, IMPLIED, OR STATUTORY, INCLUDING WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, NON-INFRINGEMENT,
ACCURACY, AND ANY WARRANTIES ARISING OUT OF COURSE OF DEALING, COURSE OF
PERFORMANCE, OR USAGE OF TRADE.**

Some jurisdictions do not allow the exclusion of certain warranties. To the
extent applicable law (including the Magnuson-Moss Warranty Act in the U.S.,
the EU Consumer Sales Directive, and the consumer-rights statutes of the UK,
Australia, Canada, and other jurisdictions) provides warranties that cannot be
disclaimed, those warranties apply.
```

---

## Limitation of liability (with EU/UK carve-out)

```
**TO THE MAXIMUM EXTENT PERMITTED BY LAW:**

(A) IN NO EVENT WILL [ENTITY_LEGAL_NAME], ITS AFFILIATES, OR ITS LICENSORS BE
LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR
PUNITIVE DAMAGES, OR ANY LOSS OF PROFITS, REVENUE, DATA, GOODWILL, OR BUSINESS
OPPORTUNITY, ARISING OUT OF OR RELATED TO THE SERVICE OR THESE TERMS, EVEN IF
WE HAVE BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

(B) OUR TOTAL AGGREGATE LIABILITY TO YOU FOR ALL CLAIMS RELATING TO THE SERVICE
OR THESE TERMS WILL NOT EXCEED THE GREATER OF (I) THE AMOUNT YOU PAID US FOR
THE SERVICE IN THE 12 MONTHS BEFORE THE EVENT GIVING RISE TO LIABILITY, OR
(II) ONE HUNDRED U.S. DOLLARS (US$100).

(C) THE LIMITATIONS IN THIS SECTION APPLY REGARDLESS OF THE LEGAL THEORY ON
WHICH THE CLAIM IS BASED (CONTRACT, TORT, STRICT LIABILITY, OR OTHERWISE) AND
EVEN IF A LIMITED REMEDY FAILS OF ITS ESSENTIAL PURPOSE.**

Carve-outs. Nothing in these Terms limits or excludes liability for:
(i) death or personal injury caused by negligence; (ii) fraud or fraudulent
misrepresentation; (iii) any liability that cannot be limited or excluded under
applicable law. If you are a consumer resident in the EEA, UK, or another
jurisdiction where consumer-law limits cannot be contracted away, the limits
above apply only to the extent permitted by your local law.
```

---

## Arbitration agreement (NAM / AAA template)

```
You and [ENTITY_LEGAL_NAME] agree that any dispute, claim, or controversy
arising out of or relating to (i) these Terms, (ii) the Service, (iii) any
product or feature of the Service, (iv) advertising of the Service, or (v) the
relationship between us — including the validity, scope, or enforceability of
this arbitration agreement itself ("Dispute") — will be resolved by binding
individual arbitration rather than in court, subject to the carve-outs below.

This agreement to arbitrate is governed by the Federal Arbitration Act, 9 U.S.C.
§§ 1 et seq. and applies to the maximum extent permitted by law.

Arbitration will be administered by [PROVIDER — AAA or NAM] under its consumer
arbitration rules then in effect (and, for any mass-arbitration filing, its
mass-arbitration supplementary procedures then in effect).

Carve-outs:
- Small-claims actions may be brought in small-claims court
- Either party may seek injunctive relief from a court of competent jurisdiction
  to protect intellectual property, confidential information, or trade secrets
- Nothing in this Section limits your right to seek public-injunctive relief
  under California law (McGill v. Citibank, N.A., 2 Cal. 5th 945 (2017))
- EEA, UK, and Swiss consumers are not bound by this arbitration agreement;
  their disputes are heard in their local courts under local law
- Sexual-assault and sexual-harassment claims may be brought in court at the
  claimant's election, as provided by 9 U.S.C. §§ 401–402 (EFASASHA)
```

---

## Class-action waiver (with severability fallback)

```
YOU AND WE EACH AGREE THAT ANY DISPUTE WILL BE BROUGHT IN OUR INDIVIDUAL
CAPACITIES, NOT AS A PLAINTIFF OR CLASS MEMBER IN ANY PURPORTED CLASS,
COLLECTIVE, REPRESENTATIVE, MASS, OR CONSOLIDATED ACTION.

The arbitrator may not consolidate the claims of more than one person, and may
not preside over any form of representative or class proceeding (other than the
mass-arbitration procedures expressly adopted above). If a court or arbitrator
determines that this class-action waiver is unenforceable as to a particular
claim or relief, then the remainder of the arbitration agreement remains in
effect and that particular claim or relief will be severed and proceed in a
court of competent jurisdiction in [GOVERNING_LAW_STATE].

TO THE EXTENT ANY DISPUTE IS NOT SUBJECT TO ARBITRATION, YOU AND WE EACH WAIVE
THE RIGHT TO A JURY TRIAL.
```

---

## 30-day opt-out

```
You have the right to opt out of the arbitration agreement and the class-action
waiver. To opt out, send a written notice within 30 days after you first accept
these Terms to:

[ENTITY_LEGAL_NAME] — Arbitration Opt-Out
[ENTITY_POSTAL_ADDRESS]
Email: [LEGAL_CONTACT_EMAIL] (subject: "Arbitration Opt-Out")

Your notice must include your full name, the email address associated with your
account, and a clear statement that you want to opt out. Opting out has no other
effect on your relationship with us.
```

---

## DMCA designated agent

```
If you believe content on the Service infringes your copyright, please send a
written notice that complies with the Digital Millennium Copyright Act
(17 U.S.C. § 512) to our designated agent:

Copyright Agent — [ENTITY_LEGAL_NAME]
[COPYRIGHT_AGENT_ADDRESS]
Email: [COPYRIGHT_AGENT_EMAIL — e.g., copyright@[domain]]

A complete notice must include: (1) a signature, (2) identification of the
copyrighted work, (3) identification of the allegedly infringing material with
its URL, (4) your contact information, (5) a statement of good-faith belief
that the use is not authorised, and (6) a statement under penalty of perjury
that the information is accurate and that you are authorised to act on the
copyright owner's behalf.
```

---

## Apple third-party-beneficiary clause (REQUIRED for iOS)

```
You and we acknowledge and agree that Apple, and Apple's subsidiaries, are
third-party beneficiaries of these Terms, and that upon your acceptance of
these Terms, Apple will have the right (and will be deemed to have accepted the
right) to enforce these Terms against you as a third-party beneficiary of these
Terms.
```

---

## Changes to terms (with EU notice + cancel right)

```
We may update these Terms from time to time. The "Last updated" date at the top
reflects the most recent change. For **material changes** — including changes
to dispute resolution, fees, key user rights, or other terms that we consider
material in our reasonable judgement — we will notify you by:

- Email to the address associated with your account (where available)
- An in-product banner or notice when you next use the Service
- Posting a notice on [WEBSITE_URL]

Material changes take effect at least 30 days after we notify you, unless an
earlier effective date is required by law. Your continued use of the Service
after the effective date constitutes acceptance. If you do not agree to a
material change, you can stop using the Service and delete your account.
```

---

## Severability (the right way)

```
If any provision of these Terms is held unenforceable, that provision will be
modified to the minimum extent necessary to make it enforceable (or, if not
possible, severed); the remainder of these Terms remain in full force. The
unenforceability of the class-action waiver in any particular case does not
invalidate the rest of the arbitration agreement.
```

---

## Disclaimer (always end the ToS with this)

```
*These Terms of Service were prepared with reference to the requirements of the
Apple Developer Program Licence Agreement and Schedule 1 Minimum Terms, Apple
App Store Review Guideline 3.1.2, the Federal Arbitration Act, the 2024–2025
AAA and JAMS mass-arbitration rules, the federal Restore Online Shoppers'
Confidence Act, the California Automatic Renewal Law as amended by AB-2863
(effective July 2025), the New York Auto-Renewal Law (GBL § 527-a as amended by
S-3008), other state auto-renewal laws, the Digital Millennium Copyright Act,
Section 230 of the Communications Decency Act, the EU Digital Services Act,
the EU Consumer Rights Directive, the UK Consumer Rights Act 2015, the UK
Online Safety Act, the EU AI Act, and other applicable consumer-protection laws.*

*These Terms are intended as a starting point. They are **not a substitute for
advice from a qualified attorney** licensed in your jurisdiction. Before
publishing, please have these Terms reviewed by counsel — particularly if your
Service involves health, financial, biometric, children's, gambling, or
AI-generated content; if you operate in heavily regulated industries; or if
you market in jurisdictions with novel or rapidly evolving consumer-protection
regimes.*

*[ENTITY_LEGAL_NAME] is responsible for the accuracy of the disclosures above.
Discrepancies between these Terms and our actual practices may be deceptive
under the FTC Act § 5 and the consumer-protection laws of the jurisdictions
where you have users; please report any you spot to [LEGAL_CONTACT_EMAIL].*
```
