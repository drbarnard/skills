<!--
MASTER TERMS OF SERVICE TEMPLATE
================================
This is the skeleton the terms-of-service-generator skill fills in.

Conventions:
- Bracketed UPPERCASE = placeholders the skill MUST fill from interview answers
- {{#if condition}} ... {{/if}} = conditional blocks; include only when condition is true
- HTML comments = generation instructions for the skill; MUST be stripped from output
- All section headers use # / ## / ### markdown
- Bold ALLCAPS warranty and liability disclaimers are conventional — keep them

Drop empty sections rather than leaving them with "N/A" filler — but ALWAYS keep
the legal disclaimer at the end.
-->

# Terms of Service

**Last updated:** [LAST_UPDATED_DATE]
**Effective date:** [EFFECTIVE_DATE]

{{#if include_summary_table}}
## At a glance

| Topic | Summary |
|---|---|
| Who you are agreeing with | [ENTITY_LEGAL_NAME] |
| What we provide | [PRODUCT_NAME] — [SHORT_DESCRIPTION] |
| Your account | You need to be at least [MINIMUM_AGE] and agree to these terms |
{{#if has_subscription}}| Subscriptions | [SUBSCRIPTION_SUMMARY — e.g., "$9.99/month or $59/year, auto-renews, cancel anytime in [SETTINGS_PATH]"] |{{/if}}
{{#if has_user_content}}| What you create | You own your content; you grant us a limited license so we can host and display it |{{/if}}
{{#if has_ai}}| AI features | You own your inputs and outputs. AI outputs may be wrong — don't use them for medical, legal, or financial decisions. |{{/if}}
{{#if has_arbitration}}| Disputes | Mostly handled through individual arbitration in [STATE]. You can opt out within 30 days. Small-claims court is always available. |{{/if}}
| Contact | [LEGAL_CONTACT_EMAIL] |

*This summary is for convenience only. The full terms below control.*
{{/if}}

---

## 1. Agreement to these terms

These Terms of Service (the **"Terms"**) are a binding agreement between you and **[ENTITY_LEGAL_NAME]** (**"we,"** **"us,"** **"our,"** or **"[ENTITY_SHORT_NAME]"**) governing your use of **[PRODUCT_NAME]** (the **"[PRODUCT_SHORT_NAME]"** or the **"Service"**), including our {{#if has_ios}}iOS app{{/if}}{{#if has_android}}{{#if has_ios}}, {{/if}}Android app{{/if}}{{#if has_web}}{{#if has_ios_or_android}}, and {{/if}}website at [WEBSITE_URL]{{/if}}, and any related software, content, and services we make available.

**Please read these Terms carefully.** They include important provisions about how disputes between us are resolved — in particular, [Section 23](#23-dispute-resolution-binding-individual-arbitration) requires most disputes to be resolved by binding individual arbitration and [Section 24](#24-class-action-waiver-and-jury-trial-waiver) waives your right to participate in class actions and jury trials. **You can opt out of the arbitration agreement within 30 days of first accepting these Terms** — see [Section 25](#25-30-day-opt-out-of-arbitration).

By creating an account, downloading, installing, accessing, or using the Service, you confirm that you have read these Terms and agree to be bound by them. **If you do not agree, do not use the Service.**

If you are agreeing on behalf of an organisation, you represent that you have the authority to bind the organisation, and "**you**" refers to both you individually and that organisation.

---

## 2. Who we are

These Terms are an agreement between you and:

> **[ENTITY_LEGAL_NAME]**
> [ENTITY_POSTAL_ADDRESS]
> [ENTITY_COUNTRY]

You can reach us at **[LEGAL_CONTACT_EMAIL]** for any question, complaint, or legal notice regarding these Terms.

For privacy matters, see our [Privacy Policy]([PRIVACY_POLICY_URL]).

---

## 3. Eligibility and account

### 3.1 Eligibility

You must be at least **[MINIMUM_AGE — typically 13 in the US, 16 in many EU member states, 18 in India, your jurisdiction's age of digital consent]** years old to use the Service. By accepting these Terms, you represent that you meet this minimum age, that you are not barred from using the Service under the laws of any jurisdiction that applies to you, and that you are not on any U.S. government list of prohibited or restricted parties.

{{#if children_section_applicable}}
**Parents and guardians:** if you are between [MINIMUM_AGE_LOWER] and 18, you may use the Service only with your parent or guardian's consent and supervision. By accepting these Terms, your parent or guardian agrees to be bound by them on your behalf.
{{/if}}

### 3.2 Account creation

{{#if requires_account}}
To use the Service, you create an account. You agree to:

- Provide accurate, current, and complete information
- Keep your account information up to date
- Keep your password (or other authentication credentials) confidential
- Be responsible for all activity that occurs under your account
- Notify us immediately at **[LEGAL_CONTACT_EMAIL]** of any unauthorised access

We may suspend or terminate your account if any information you provide is inaccurate, incomplete, or violates these Terms.
{{else}}
You may use the Service without creating an account, subject to these Terms.
{{/if}}

### 3.3 Account deletion

You can delete your account at any time in **[DELETION_PATH — e.g., "Settings → Account → Delete Account"]**. See our [Privacy Policy]([PRIVACY_POLICY_URL]) for details on what we do with your data after deletion.

---

## 4. License to use the Service

Subject to your compliance with these Terms, we grant you a **limited, personal, non-exclusive, non-transferable, non-sublicensable, revocable licence** to access and use the Service for your personal{{#if also_business_use}}, internal-business{{/if}} use.

{{#if has_ios_or_macos_app}}
For iOS, iPadOS, macOS, watchOS, tvOS, and visionOS apps installed from Apple's App Store, this licence is also subject to the **Usage Rules** in the Apple Media Services Terms and Conditions and to the additional terms in [Section 28](#28-apple-specific-terms-ios--ipados--macos-apps).
{{/if}}

You may not:
- Copy, modify, distribute, sell, lease, lend, or sublicense any part of the Service
- Reverse-engineer, decompile, disassemble, or attempt to derive the source code, except to the extent applicable law permits
- Use any robot, spider, scraper, or other automated means to access the Service except as expressly permitted by us in writing
- Bypass, disable, or otherwise interfere with any security, authentication, or rate-limiting feature of the Service
- Use the Service to build a competing product or to copy any features, functions, or graphics of the Service
- Remove, alter, or obscure any proprietary notices on the Service
- Use the Service in any way prohibited by applicable law (including U.S. export controls — see [Section 33](#33-export-controls-and-government-end-users))

This licence terminates automatically if you violate these Terms or if we terminate your access (see [Section 17](#17-suspension-and-termination)).

---

## 5. Acceptable use

You agree not to use the Service to:

- Violate any law, regulation, or third-party right
- Infringe any patent, trademark, copyright, trade secret, or other intellectual-property right
- Harass, threaten, defame, or stalk any person
- Engage in any sexually explicit conduct involving minors, or to upload, store, or transmit any child sexual abuse material (CSAM) — see [Section 15](#15-copyright-and-dmca) for our reporting procedure
- Upload or transmit any virus, malware, trojan, ransomware, or other malicious code
- Attempt to gain unauthorised access to any account, computer system, or network
- Engage in fraud, money laundering, or financing of terrorism
- Send unsolicited bulk communications, spam, or chain letters
- Misrepresent your identity or affiliation
- Use the Service for any high-risk application where failure of the Service could lead to death, personal injury, or severe environmental or property damage (e.g., operation of nuclear facilities, life-support, aircraft navigation, weapons-control systems)
{{#if has_ai}}- Use any AI feature in ways prohibited by [Section 10.5](#105-prohibited-uses-of-ai-features){{/if}}

We may investigate and respond to suspected violations and may report violations to law enforcement.

---

{{#if has_user_content}}
## 6. User content

### 6.1 Your content

The Service lets you create, upload, post, share, or store text, images, audio, video, files, or other content ("**Your Content**"). **You retain all ownership rights in Your Content** as between you and us.

### 6.2 Licence to us

You grant us a **worldwide, non-exclusive, royalty-free, sublicensable, and transferable licence** to host, store, reproduce, transmit, display, modify (only as necessary to operate the Service, e.g., resizing or transcoding), publicly perform, and distribute Your Content **solely** to operate, provide, develop, and improve the Service and to comply with applicable law.

If Your Content is shared, posted, or made public through the Service, the licence above extends to the audiences you select.

{{#if uses_user_content_for_marketing}}
With your express permission, we may also use Your Content for promotion and marketing of the Service. We will ask you separately each time and you can revoke permission at any time.
{{/if}}

We do not claim any ownership in Your Content.

### 6.3 Your representations

By submitting Your Content, you represent and warrant that:

- You own Your Content or have all rights, licences, and permissions needed to grant the licence above
- Your Content does not infringe any third party's intellectual-property, privacy, publicity, or other rights
- Your Content does not violate any law, regulation, or these Terms
- You are responsible for Your Content and the consequences of submitting it

### 6.4 Moderation

We do not pre-screen all user content but we **may** review, remove, or refuse content that we believe violates these Terms or applicable law. We are not obligated to monitor user content and we are not responsible for it. **You are responsible for the content you upload.**

{{#if has_eu_users}}When we restrict access to or remove Your Content, we will provide you a statement of reasons and an opportunity to appeal as required by the EU Digital Services Act — see [Section 16](#16-notice-and-action-eu-dsa-and-reporting-illegal-content).{{/if}}
{{/if}}

---

{{#if has_subscription}}
## 7. Subscriptions, billing, and cancellation

### 7.1 Subscription plans

We offer the following subscription plans for [PRODUCT_NAME]:

| Plan | Price | Billing cycle | Includes |
|---|---|---|---|
{{#each subscription_plans}}
| [PLAN_NAME] | [PRICE] | [BILLING_CYCLE] | [FEATURES] |
{{/each}}

Prices are exclusive of applicable taxes unless stated otherwise. **All prices are in [CURRENCY] unless otherwise displayed at purchase.**

### 7.2 Auto-renewal disclosure (clear and conspicuous)

**YOUR SUBSCRIPTION WILL AUTOMATICALLY RENEW** at the end of each billing cycle until you cancel. We will automatically charge the payment method you provided **[CHARGE_TIMING — e.g., "within 24 hours of the start of each new billing cycle"]** at the then-current price.

**By starting a subscription, you give us express affirmative consent to charge you for the subscription on a recurring basis until you cancel.** You can review the price, billing cycle, and renewal terms before purchase and at any time in **[SUBSCRIPTION_MANAGEMENT_PATH — e.g., "Settings → Subscription"]**.

### 7.3 How to cancel

You can cancel at any time. **Cancellation takes effect at the end of the then-current billing cycle**, and you keep access to paid features until that date. We do not pro-rate for partial cycles.

To cancel:
{{#if subscription_via_apple}}
- **If you subscribed through Apple's App Store** (iOS, iPadOS, macOS, tvOS, watchOS, visionOS), manage and cancel your subscription at **iOS Settings → [your name] → Subscriptions → [PRODUCT_NAME]**, or by following Apple's [cancellation instructions](https://support.apple.com/HT202039).
{{/if}}
{{#if subscription_via_google}}
- **If you subscribed through Google Play** (Android), manage and cancel at **Google Play app → Profile → Payments & subscriptions → Subscriptions → [PRODUCT_NAME]**.
{{/if}}
{{#if subscription_via_web}}
- **If you subscribed directly on our website**, cancel at **[WEB_CANCELLATION_URL]** (or in **Settings → Subscription** when you are signed in). Cancellation takes effect immediately for renewal purposes.
{{/if}}

**The cancellation method available to you matches the method you used to sign up** (this complies with California Civil Code § 17602(c) and the federal Restore Online Shoppers' Confidence Act).

### 7.4 Annual reminder

For subscriptions with a renewal period of one year or more, we will send you a reminder by email **15 to 45 days before each renewal**, reminding you of the upcoming renewal, the price, and how to cancel. (This complies with California Civil Code § 17602(b)(2) and equivalent New York, Illinois, Oregon, and Vermont law.)

### 7.5 Price changes

If we change the price of your subscription, we will notify you by email at least **30 days before the change takes effect**. The new price will not apply to you until you have provided your express affirmative consent to the new price *or* the change has been the subject of a notice that meets the requirements of California Civil Code § 17602(c) and New York General Business Law § 527-a. If you do not consent, you may cancel the subscription before the new price takes effect and we will not charge you the new price.

### 7.6 Free trials and promotional offers

See [Section 8](#8-free-trials-and-promotional-offers).

### 7.7 Failed payments

If we are unable to charge your payment method, we may suspend or downgrade your access to paid features. We may retry the charge for a reasonable period (typically up to **[RETRY_PERIOD — e.g., "16 days"]**) and notify you so you can update your payment information.

### 7.8 Taxes

You are responsible for any taxes (including sales, use, value-added, or similar taxes) that apply to your subscription, except for taxes on our net income. Where required, we will collect taxes at checkout and remit them to the appropriate authority.

{{#if subscription_via_apple_or_google}}
### 7.9 Subscriptions purchased through app stores

For subscriptions purchased through Apple's App Store or Google Play, **the app store, not us, is the merchant of record**. The app store's terms govern the billing relationship, refunds, taxes, and dispute resolution for that purchase. See:
- Apple: <https://www.apple.com/legal/internet-services/itunes/>
- Google Play: <https://play.google.com/intl/en_us/about/play-terms/>
{{/if}}
{{/if}}

---

{{#if offers_free_trial}}
## 8. Free trials and promotional offers

### 8.1 Free trial terms

We may offer a **[TRIAL_LENGTH]-day free trial** to new subscribers. To start the trial, you provide payment information; **we will not charge you during the trial period**, but your subscription will automatically convert to a paid subscription at the end of the trial unless you cancel before the trial ends.

We will remind you by email at least **3 to 7 days before the trial ends** that the trial is about to convert and how to cancel without being charged.

### 8.2 Promotional pricing

If we offer a promotional or introductory price (e.g., "first month free", "$1 for 3 months", "lifetime upgrade"), the promotional terms will be displayed at purchase. After the promotional period, your subscription will renew at the standard price disclosed at purchase, subject to [Section 7](#7-subscriptions-billing-and-cancellation).

### 8.3 One free trial per person

Free trials and introductory offers are limited to one per person and per household unless otherwise stated. We may refuse a free trial or void a promotional charge if we determine, in good faith, that you have used the same offer before, used multiple accounts, or otherwise abused promotional offers.
{{/if}}

---

## 9. Refunds

{{#if has_no_refund_policy}}
**Subscriptions and one-time purchases are non-refundable**, except where required by applicable law (including the 14-day right of withdrawal under EU and UK consumer law, the California Automatic Renewal Law's pro-rata refund right for unconsented price changes, and the refund mechanics of the relevant app store).
{{/if}}

{{#if has_refund_policy}}
[REFUND_POLICY_DESCRIPTION]
{{/if}}

### Refunds through app stores

For purchases made through Apple's App Store or Google Play, refunds are administered by the app store, not us, subject to the app store's terms. To request a refund:
- Apple: <https://reportaproblem.apple.com/>
- Google Play: <https://support.google.com/googleplay/answer/2479637>

### EU / UK 14-day right of withdrawal

If you are a consumer in the European Economic Area, the United Kingdom, or Switzerland, you have the right to withdraw from a purchase of digital content within **14 days** of the purchase, **unless** you have expressly consented to immediate delivery of the digital content and acknowledged that you lose your right of withdrawal by doing so. By purchasing a subscription or downloading content from us, you expressly consent to immediate delivery and acknowledge that you waive your withdrawal right for any subscription period in which the content has already been delivered. The right of withdrawal does not apply to digital content already delivered to you that you have already begun to access.

---

{{#if has_ai}}
## 10. AI features and outputs

### 10.1 What our AI features do

[PRODUCT_NAME] includes AI-powered features that [DESCRIBE — e.g., "generate writing suggestions, summarise documents, transcribe audio, generate images"]. When you use these features, your inputs (such as prompts, files, or selected text — collectively, **"Inputs"**) are processed by [AI_PROVIDER_LIST — e.g., "OpenAI, Anthropic, or our own models"] to produce a response (**"Outputs"**).

### 10.2 Ownership

As between you and us:
- **You own your Inputs.** You grant us (and our AI providers, to the limited extent they need it to provide their services to us) a worldwide, royalty-free licence to use your Inputs to generate Outputs and to operate, secure, and improve the Service.
- **You own the Outputs** generated for you from your Inputs, to the extent ownership is available under applicable law. (We note that the U.S. Copyright Office has taken the position that purely AI-generated material may not be copyrightable; we make no representation that any Output is or is not eligible for copyright protection.)
- The Service, the underlying models, and any improvements to the Service are owned by us or our licensors (see [Section 12](#12-intellectual-property)).

### 10.3 No training on your inputs without consent

**We will not use your Inputs or Outputs to train our or our providers' AI models** unless you separately opt in. Our AI provider agreements contractually prohibit them from using your Inputs or Outputs to train their foundation models for any other customer.

### 10.4 Accuracy disclaimer

**AI OUTPUTS MAY BE WRONG, OFFENSIVE, INAPPROPRIATE, NOT REFLECT REAL PEOPLE OR FACTS, OR OTHERWISE NOT WHAT YOU EXPECTED.** Language models and other generative AI systems can produce **hallucinations** — text or content that sounds plausible but is inaccurate or invented. You are responsible for evaluating Outputs before relying on them, and **you should not use Outputs as the sole basis for any medical, legal, financial, employment, or other professionally-advised decision.** Outputs are not a substitute for professional advice.

We make **no warranty** that any Output is accurate, complete, current, non-infringing, fit for a particular purpose, or free from bias. See [Section 18](#18-disclaimers-and-warranties).

### 10.5 Prohibited uses of AI features

You must not use any AI feature to:
- Generate sexual content involving minors (CSAM) or any other content the production of which is unlawful in your jurisdiction
- Generate content that defames a real person, incites violence, or facilitates a credible threat
- Engage in **biometric identification of natural persons** in a manner prohibited by the EU AI Act or other applicable law
- Engage in **social scoring** of natural persons in a manner prohibited by the EU AI Act
- Produce material to manipulate elections, defraud voters, or otherwise interfere with democratic processes
- Generate material designed to evade content-moderation systems on other platforms (e.g., for spam, scam, or abuse purposes)
- Generate medical, legal, financial, or psychological advice that the recipient may reasonably rely on without professional review
- Make consequential decisions about individuals (employment, credit, housing, insurance, healthcare access) without a meaningful human review
- Train a competing AI model
- Produce content designed to harass, intimidate, or impersonate another person without their consent
- Misrepresent Outputs as having been created by a human in contexts where that misrepresentation would deceive a reasonable person

### 10.6 Watermarking and provenance

Where we add visible or invisible watermarks, content-credentials metadata (C2PA), or other provenance signals to Outputs, you agree not to remove, alter, or obscure them.

### 10.7 Our right to limit use

We may impose rate limits, content filters, and other technical or contractual restrictions on AI features at any time, including suspending access for users who violate this Section 10. Some AI features may not be available in all jurisdictions, including jurisdictions where AI training or output is restricted by law.
{{/if}}

---

## 11. Third-party services

The Service may include or integrate with third-party services, products, websites, content, or applications (**"Third-Party Services"**) that are not owned or controlled by us. Examples include: payment processors, authentication providers, analytics, AI models, maps, push-notification delivery, customer-support tools, and others listed in our [Privacy Policy]([PRIVACY_POLICY_URL]).

Third-Party Services are governed by the third party's own terms and privacy policies. **We are not responsible for, and do not endorse, any Third-Party Service.** Your use of a Third-Party Service is at your own risk. If you have a dispute with a Third-Party Service provider, your recourse is against the provider, not us.

---

## 12. Intellectual property

### 12.1 Our intellectual property

The Service — including all software, code, designs, text, graphics, logos, sounds, music, videos, interfaces, structure, and "look and feel" — is owned by us or our licensors and is protected by U.S. and international copyright, trademark, trade secret, patent, and other intellectual-property laws. **All rights not expressly granted in these Terms are reserved.**

"**[ENTITY_TRADEMARK_NAMES]**" and our logos are trademarks of [ENTITY_LEGAL_NAME]. You may not use them without our prior written permission. Other trademarks displayed in the Service are the property of their respective owners.

### 12.2 Open-source components

The Service includes open-source software components governed by their own licences. Notice of the open-source components and their licences is available at **[OPEN_SOURCE_NOTICE_URL — or include in-app]**.

---

## 13. Feedback

If you send us feedback, suggestions, ideas, or proposals about the Service (**"Feedback"**), you grant us a **worldwide, perpetual, irrevocable, royalty-free, sublicensable, and transferable licence** to use, modify, distribute, and otherwise exploit the Feedback for any purpose, without compensation or attribution to you. You waive any moral rights you have in the Feedback to the maximum extent permitted by law.

---

## 14. Privacy

Our [Privacy Policy]([PRIVACY_POLICY_URL]) describes how we collect, use, share, and protect your information. By using the Service, you acknowledge that you have read and understood the Privacy Policy.

---

{{#if has_user_content}}
## 15. Copyright and DMCA

We respect the intellectual-property rights of others and expect you to do the same.

### 15.1 Designated Copyright Agent

If you believe content on the Service infringes your copyright, please send a written notice that complies with the Digital Millennium Copyright Act (17 U.S.C. § 512) to our designated agent:

> **Copyright Agent — [ENTITY_LEGAL_NAME]**
> [COPYRIGHT_AGENT_ADDRESS]
> Email: **[COPYRIGHT_AGENT_EMAIL — e.g., copyright@[domain]]**

A complete notice must include:
1. A physical or electronic signature of the copyright owner (or person authorised to act on the owner's behalf)
2. Identification of the copyrighted work claimed to be infringed
3. Identification of the material that is claimed to be infringing, with information reasonably sufficient to let us locate it (e.g., a URL)
4. Your contact information (address, telephone number, email)
5. A statement that you have a good-faith belief that use of the material is not authorised by the copyright owner, its agent, or the law
6. A statement, under penalty of perjury, that the information in the notice is accurate and that you are authorised to act on the copyright owner's behalf

We will remove or disable access to allegedly infringing material expeditiously and will take reasonable steps to notify the person who posted it.

### 15.2 Counter-notice

If you believe content you submitted was removed by mistake or misidentification, you may submit a counter-notice including:
1. Your physical or electronic signature
2. Identification of the material that was removed and the location where it appeared before removal
3. A statement under penalty of perjury that you have a good-faith belief that the removal was a mistake or misidentification
4. Your name, address, and telephone number, and a statement that you consent to the jurisdiction of the federal district court for your judicial district (or, if outside the U.S., for the Northern District of California), and that you will accept service of process from the person who filed the original notice

If we receive a valid counter-notice, we will forward it to the original complainant and may restore the material in 10 to 14 business days unless the complainant notifies us that they have filed a court action.

### 15.3 Repeat infringer policy

We will, in appropriate circumstances, terminate the accounts of users who are repeat copyright infringers.

### 15.4 Misuse

Submitting a knowingly false DMCA notice or counter-notice can subject you to liability for damages under 17 U.S.C. § 512(f).
{{/if}}

---

{{#if has_eu_users_and_ugc}}
## 16. Notice-and-action (EU DSA) and reporting illegal content

If you are in the European Union and you believe content on the Service is illegal under EU law or the law of an EU member state, you can submit a notice through **[DSA_NOTICE_URL_OR_EMAIL]**. A complete notice should include:
- A sufficiently substantiated explanation of why you consider the content illegal
- A clear indication of the exact electronic location (e.g., the URL)
- Your name and email (unless you prefer to remain anonymous, which is allowed for some content categories)
- A statement of your good-faith belief that the information is accurate and complete

We will process notices in a timely, non-arbitrary, objective manner. When we restrict access to or remove content, we provide a statement of reasons to the affected user (as required by Article 17 of the Digital Services Act) and offer an internal complaint-handling mechanism (Article 20).

You may also use the out-of-court dispute settlement bodies certified by your member state's Digital Services Coordinator (Article 21).

You can report illegal content to the relevant authorities directly. Trusted flaggers (as defined in DSA Article 22) have a priority channel by contacting us at **[TRUSTED_FLAGGER_EMAIL]**.
{{/if}}

---

## 17. Suspension and termination

### 17.1 By you

You may stop using the Service and delete your account at any time as described in [Section 3.3](#33-account-deletion).

### 17.2 By us

We may suspend or terminate your access to the Service, in whole or in part, at any time, with or without notice, if we reasonably believe that:
- You have violated these Terms or any other agreement with us
- Your use of the Service creates legal, security, or operational risk for us, our users, or third parties
- We are required to do so by law or by a binding order from a court or regulator
- We have stopped providing the Service in your jurisdiction or generally

We will provide notice of suspension or termination where practical and where doing so is not prohibited by law.

### 17.3 Effect of termination

When your account is terminated:
- Your right to use the Service ends immediately
- We will delete or anonymise your personal information as described in our [Privacy Policy]([PRIVACY_POLICY_URL])
- Sections of these Terms that by their nature should survive termination (including ownership provisions, disclaimers, indemnities, limitations of liability, and dispute resolution) will survive

{{#if is_b2b}}
### 17.4 Customer Content export (B2B)

For **[EXPORT_PERIOD — typically 30 to 90 days]** after termination, on the Customer's written request we will make Customer Content available for export in a structured, commonly used, machine-readable format. After that period we may delete Customer Content from our production systems, subject to our backup-rotation schedule and any retention required by law.
{{/if}}

We are not liable to you for any termination of your access, except as expressly stated in these Terms.

---

## 18. Disclaimers and warranties

**THE SERVICE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND. TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, WE DISCLAIM ALL WARRANTIES, EXPRESS, IMPLIED, OR STATUTORY, INCLUDING WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, NON-INFRINGEMENT, ACCURACY, AND ANY WARRANTIES ARISING OUT OF COURSE OF DEALING, COURSE OF PERFORMANCE, OR USAGE OF TRADE.**

**WE DO NOT WARRANT THAT THE SERVICE WILL BE UNINTERRUPTED, ERROR-FREE, SECURE, OR FREE OF VIRUSES OR OTHER HARMFUL CODE. WE DO NOT WARRANT THAT THE SERVICE WILL MEET YOUR REQUIREMENTS, THAT DEFECTS WILL BE CORRECTED, OR THAT ANY CONTENT (INCLUDING AI OUTPUTS) IS ACCURATE, COMPLETE, OR RELIABLE.**

Some jurisdictions do not allow the exclusion of certain warranties. To the extent applicable law (including the Magnuson-Moss Warranty Act, the EU Consumer Sales Directive, and the consumer-rights statutes of the UK, Australia, Canada, and other jurisdictions) provides warranties that cannot be disclaimed, those warranties apply.

---

## 19. Limitation of liability

**TO THE MAXIMUM EXTENT PERMITTED BY LAW:**

**(A) IN NO EVENT WILL [ENTITY_LEGAL_NAME], ITS AFFILIATES, OR ITS LICENSORS BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR PUNITIVE DAMAGES, OR ANY LOSS OF PROFITS, REVENUE, DATA, GOODWILL, OR BUSINESS OPPORTUNITY, ARISING OUT OF OR RELATED TO THE SERVICE OR THESE TERMS, EVEN IF WE HAVE BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.**

**(B) OUR TOTAL AGGREGATE LIABILITY TO YOU FOR ALL CLAIMS RELATING TO THE SERVICE OR THESE TERMS WILL NOT EXCEED THE GREATER OF (I) THE AMOUNT YOU PAID US FOR THE SERVICE IN THE 12 MONTHS BEFORE THE EVENT GIVING RISE TO LIABILITY, OR (II) ONE HUNDRED U.S. DOLLARS (US$100).**

**(C) THE LIMITATIONS IN THIS SECTION APPLY REGARDLESS OF THE LEGAL THEORY ON WHICH THE CLAIM IS BASED (CONTRACT, TORT, STRICT LIABILITY, OR OTHERWISE) AND EVEN IF A LIMITED REMEDY FAILS OF ITS ESSENTIAL PURPOSE.**

**Carve-outs.** Nothing in these Terms limits or excludes liability for: (i) death or personal injury caused by negligence; (ii) fraud or fraudulent misrepresentation; (iii) any liability that cannot be limited or excluded under applicable law. **If you are a consumer resident in the EEA, UK, or another jurisdiction where consumer-law limits cannot be contracted away, the limits above apply only to the extent permitted by your local law.**

---

## 20. Indemnification

You will indemnify, defend, and hold harmless [ENTITY_LEGAL_NAME], its affiliates, and its officers, directors, employees, and agents from any claim, demand, loss, damage, cost, or expense (including reasonable attorneys' fees) arising out of or related to:
- Your use of the Service in violation of these Terms or applicable law
- Your User Content
- Your violation of any third party's rights
- Your breach of any representation or warranty in these Terms

We will promptly notify you of any claim subject to this Section 20, give you sole control of the defence and settlement (provided that any settlement that imposes a non-monetary obligation on us requires our prior written consent), and provide reasonable cooperation at your expense.

---

## 21. Governing law

These Terms are governed by the laws of **[GOVERNING_LAW_STATE — typically the state of the entity's principal place of business, e.g., the State of California]**, without regard to its conflict-of-laws principles, and by U.S. federal law to the extent applicable (including the Federal Arbitration Act, 9 U.S.C. §§ 1 *et seq.*).

The United Nations Convention on Contracts for the International Sale of Goods does not apply.

If you are a **consumer** resident in the European Economic Area, the United Kingdom, or Switzerland, this choice-of-law clause does not deprive you of the protections of the **mandatory consumer-protection laws of your country of residence**.

---

## 22. Dispute resolution: informal resolution

**Before either of us starts arbitration, small-claims court, or any other formal proceeding, we will try to resolve the dispute informally.** You agree to send an "Initial Dispute Notice" to **[LEGAL_CONTACT_EMAIL]** (or by mail to the address in [Section 2](#2-who-we-are)) describing the dispute, the relief you want, and the email address associated with your account. We will respond within **30 days**.

If we cannot resolve the dispute within **60 days** after we receive your Initial Dispute Notice (or after we send you one), either of us may commence arbitration (see [Section 23](#23-dispute-resolution-binding-individual-arbitration)) or, where permitted, small-claims court. **All statutes of limitation are tolled during the informal-resolution period.**

If a party commences arbitration without first sending an Initial Dispute Notice and participating in informal resolution in good faith, the arbitrator (or a court of competent jurisdiction) **may, on a request by the other party, stay the arbitration until informal resolution is complete.**

---

## 23. Dispute resolution: binding individual arbitration

**PLEASE READ THIS SECTION CAREFULLY. IT AFFECTS YOUR LEGAL RIGHTS, INCLUDING YOUR RIGHT TO FILE A LAWSUIT IN COURT AND TO HAVE A JURY HEAR YOUR CLAIMS.**

### 23.1 Agreement to arbitrate

You and [ENTITY_LEGAL_NAME] agree that any dispute, claim, or controversy arising out of or relating to (i) these Terms, (ii) the Service, (iii) any product or feature of the Service, (iv) advertising of the Service, or (v) the relationship between us — including the validity, scope, or enforceability of this arbitration agreement itself ("**Dispute**") — **will be resolved by binding individual arbitration** rather than in court, subject to the carve-outs in this Section 23.

This agreement to arbitrate is governed by the **Federal Arbitration Act, 9 U.S.C. §§ 1 *et seq.*** and applies to the maximum extent permitted by law.

### 23.2 Arbitration provider and rules

Arbitration will be administered by **[ARBITRATION_PROVIDER — recommended: National Arbitration and Mediation (NAM) or American Arbitration Association (AAA); not recommended without express adoption: JAMS]** under its consumer arbitration rules then in effect (and, for any mass-arbitration filing, its mass-arbitration supplementary procedures then in effect). The rules of [ARBITRATION_PROVIDER] are available at **[ARBITRATION_PROVIDER_RULES_URL]**.

If the chosen provider is unavailable to administer the arbitration consistent with these Terms, the parties will jointly select an alternative provider.

### 23.3 Carve-outs

The following are **not subject** to mandatory arbitration:
- **Small-claims actions.** Either party may bring a claim in small-claims court if it qualifies for that court's jurisdiction and stays in that court.
- **Injunctive relief for intellectual-property and confidentiality.** Either party may seek injunctive or other equitable relief from a court of competent jurisdiction to protect its intellectual property, confidential information, or trade secrets.
- **Public-injunctive relief (California).** Nothing in this Section limits your right to seek public-injunctive relief under California law (see *McGill v. Citibank, N.A.*, 2 Cal. 5th 945 (2017)). If a court finds that the public-injunctive-relief claim cannot be arbitrated, that claim will be severed and brought in a court of competent jurisdiction in California; the remainder of the Dispute will proceed in arbitration.
- **EEA, UK, and Swiss consumers** are not bound by the arbitration agreement; their Disputes are heard in the courts of their country of residence under the mandatory consumer-protection laws of that country.

### 23.4 Procedure

Arbitration will be conducted by a single arbitrator. **For Disputes seeking US$25,000 or less, the arbitration will be conducted on documents only (no in-person or video hearing) unless the arbitrator decides a hearing is necessary.** For larger Disputes, hearings will be conducted by video unless both parties agree otherwise.

Unless otherwise required by the rules of the provider, the arbitration will be conducted in **English**, seated in **[ARBITRATION_SEAT — typically the county of the entity's principal place of business]**, and governed by the law of **[GOVERNING_LAW_STATE]**. The arbitrator's award will be in writing and may be entered as a judgment in any court of competent jurisdiction.

### 23.5 Fees

We will pay the arbitration filing fees and the arbitrator's fees and expenses to the extent the rules of the provider require us to do so. If you are the claimant and your claim is for US$10,000 or less, **we will pay all arbitration fees** (filing fees, administrative fees, and arbitrator's compensation), unless the arbitrator determines your claim is frivolous or brought for an improper purpose. Each party otherwise pays its own attorneys' fees and costs, except as otherwise provided by applicable law or by an order of the arbitrator.

### 23.6 Mass arbitration

If 25 or more similar Disputes are filed against us by or with the assistance of the same or coordinated counsel within a 60-day period, the parties agree to follow the mass-arbitration supplementary procedures of the chosen provider (including the appointment of a process arbitrator, bellwether or batch protocols, and mandatory mediation as those procedures require). To facilitate efficient resolution, the parties agree that no individual merits hearing will be conducted until the mandatory mediation step is complete. **Nothing in this paragraph is intended to limit, waive, or supersede a claimant's substantive rights**; the procedures are administrative.

### 23.7 Confidentiality of arbitration

Arbitration proceedings will be confidential except as necessary to enforce or challenge an award.

---

## 24. Class-action waiver and jury-trial waiver

**YOU AND WE EACH AGREE THAT ANY DISPUTE WILL BE BROUGHT IN OUR INDIVIDUAL CAPACITIES, NOT AS A PLAINTIFF OR CLASS MEMBER IN ANY PURPORTED CLASS, COLLECTIVE, REPRESENTATIVE, MASS, OR CONSOLIDATED ACTION.**

The arbitrator may not consolidate the claims of more than one person, and may not preside over any form of representative or class proceeding (other than the mass-arbitration procedures in [Section 23.6](#236-mass-arbitration)). If a court or arbitrator determines that this class-action waiver is unenforceable as to a particular claim or relief, then the remainder of the arbitration agreement remains in effect and that particular claim or relief will be severed and proceed in a court of competent jurisdiction in [GOVERNING_LAW_STATE].

**TO THE EXTENT ANY DISPUTE IS NOT SUBJECT TO ARBITRATION, YOU AND WE EACH WAIVE THE RIGHT TO A JURY TRIAL.**

---

## 25. 30-day opt-out of arbitration

**You have the right to opt out of the arbitration agreement in [Section 23](#23-dispute-resolution-binding-individual-arbitration) and the class-action waiver in [Section 24](#24-class-action-waiver-and-jury-trial-waiver).**

To opt out, send a written notice within **30 days after you first accept these Terms** to:

> [ENTITY_LEGAL_NAME] — Arbitration Opt-Out
> [ENTITY_POSTAL_ADDRESS]
> Email: **[LEGAL_CONTACT_EMAIL]** (subject: "Arbitration Opt-Out")

The notice must include your full name, the email address associated with your account (or other identifying information that lets us match the notice to your account), and a clear statement that you want to opt out of the arbitration agreement.

If you opt out, neither party will be bound by the arbitration agreement or the class-action waiver. Opting out has no other effect on your relationship with us.

---

## 26. Changes to these terms

We may update these Terms from time to time. The **"Last updated"** date at the top reflects the most recent change. For **material changes** — including changes to dispute resolution, fees, key user rights, or other terms that we consider material in our reasonable judgement — we will notify you by:

- Email to the address associated with your account (where available)
- An in-product banner or notice when you next use the Service
- Posting a notice on **[WEBSITE_URL]**

Material changes take effect **at least 30 days** after we notify you, unless an earlier effective date is required by law. **Your continued use of the Service after the effective date constitutes acceptance.** If you do not agree to a material change, you can stop using the Service and delete your account.

For changes to the **price** of a subscription or the **automatic-renewal terms**, see [Section 7.5](#75-price-changes).

A history of prior versions is available on request.

---

## 27. General

**Severability.** If any provision of these Terms is held unenforceable, that provision will be modified to the minimum extent necessary to make it enforceable (or, if not possible, severed); the remainder of these Terms remain in full force. The unenforceability of the class-action waiver in any particular case does not invalidate the rest of the arbitration agreement.

**No waiver.** Our failure to enforce any provision is not a waiver of our right to enforce it later.

**Entire agreement.** These Terms, together with our [Privacy Policy]([PRIVACY_POLICY_URL]){{#if has_other_legal}} and any other agreement we have with you (e.g., [OTHER_AGREEMENT_LIST]){{/if}}, form the entire agreement between us regarding the Service and supersede any prior or contemporaneous communications.

**Assignment.** You may not assign or transfer these Terms or your rights under them without our prior written consent; any attempted assignment in violation is void. We may assign these Terms (in whole or in part) to any of our affiliates or successors in connection with a merger, acquisition, financing, reorganisation, sale of assets, or by operation of law, on notice to you.

**No third-party beneficiaries.** Except as expressly set out (including Apple's third-party-beneficiary status in [Section 28](#28-apple-specific-terms-ios--ipados--macos-apps)), these Terms do not give any rights to any third party.

**Notices to you.** We may give you notice by email (to the address associated with your account), by posting on the Service, or by any other reasonable means.

**Notices to us.** Legal notices to us must be sent to **[LEGAL_CONTACT_EMAIL]** and (for service of process) to the postal address in [Section 2](#2-who-we-are).

**Electronic communications.** You consent to receive communications from us electronically. You agree that any contractual notices, agreements, disclosures, or other communications we send electronically satisfy any legal requirement that they be in writing, subject to applicable law (including ESIGN and UETA in the U.S.).

**Force majeure.** Neither party is liable for any failure or delay in performance due to causes outside its reasonable control (including natural disasters, war, terrorism, riots, embargoes, acts of civil or military authorities, fire, floods, accidents, network outages, supplier failure, or pandemic).

**Independent contractors.** Nothing in these Terms creates a partnership, joint venture, agency, fiduciary, or employment relationship between us.

**Headings.** Headings are for convenience only and do not affect interpretation.

---

{{#if has_ios_or_macos_app}}
## 28. Apple-specific terms (iOS / iPadOS / macOS / watchOS / tvOS / visionOS apps)

This Section applies to any version of the Service that you download from Apple's App Store. The terms in this Section are required by Apple's Schedule 1 / Minimum Terms of Developer's End-User Licence Agreement. **If anything in this Section conflicts with any other part of these Terms, this Section controls *for the relationship between you and Apple regarding the App Store version of the Service*.**

### 28.1 Acknowledgement

You and we acknowledge that these Terms are concluded **between you and us only**, and not with Apple Inc. ("Apple"). **We, not Apple, are solely responsible for the App Store version of [PRODUCT_NAME] (the "Licensed Application") and its content.** These Terms do not provide for usage rules for the Licensed Application that conflict with the Apple Media Services Terms and Conditions in effect when you download the Licensed Application.

### 28.2 Scope of licence

The licence we grant you for the Licensed Application is **a non-transferable licence to use the Licensed Application on any Apple-branded products that you own or control**, as permitted by the Usage Rules in the Apple Media Services Terms and Conditions, except that the Licensed Application may also be accessed and used by other accounts associated with you via Family Sharing or volume purchasing.

### 28.3 Maintenance and support

**We, not Apple, are solely responsible** for providing any maintenance and support services with respect to the Licensed Application as specified in these Terms or as required by applicable law. You and we acknowledge that Apple has **no obligation whatsoever** to furnish any maintenance or support services with respect to the Licensed Application.

### 28.4 Warranty

**We, not Apple, are solely responsible** for any product warranties, whether express or implied by law, to the extent not effectively disclaimed in these Terms. In the event of any failure of the Licensed Application to conform to any applicable warranty, you may notify Apple, and **Apple will refund the purchase price** (if any) for the Licensed Application to you. **To the maximum extent permitted by law, Apple has no other warranty obligation** with respect to the Licensed Application, and any other claims, losses, liabilities, damages, costs, or expenses attributable to any failure to conform to any warranty will be **our sole responsibility**.

### 28.5 Product claims

**We, not Apple, are responsible** for addressing any claims by you or any third party relating to the Licensed Application or your possession or use of it, including (i) product-liability claims; (ii) any claim that the Licensed Application fails to conform to any applicable legal or regulatory requirement; and (iii) claims arising under consumer-protection, privacy, or similar legislation, including claims related to {{#if uses_healthkit}}HealthKit{{/if}}{{#if uses_homekit}}{{#if uses_healthkit}} and {{/if}}HomeKit{{/if}}{{#unless uses_apple_frameworks}}any Apple frameworks{{/unless}}.

### 28.6 Intellectual-property rights

In the event of any third-party claim that the Licensed Application or your possession and use of the Licensed Application infringes that third party's intellectual-property rights, **we, not Apple, will be solely responsible** for the investigation, defence, settlement, and discharge of any such intellectual-property infringement claim.

### 28.7 Legal compliance

You represent and warrant that (i) you are not located in a country that is subject to a U.S. Government embargo, or that has been designated by the U.S. Government as a "terrorist supporting" country; and (ii) you are not listed on any U.S. Government list of prohibited or restricted parties.

### 28.8 Developer name and address

For Apple's Minimum Terms purposes, our contact information is:

> **[ENTITY_LEGAL_NAME]**
> [ENTITY_POSTAL_ADDRESS]
> Email: **[LEGAL_CONTACT_EMAIL]**

### 28.9 Third-party terms of agreement

You must comply with any applicable third-party terms when using the Licensed Application (for example, a wireless data services agreement when accessing the Service over your mobile network).

### 28.10 Third-party beneficiary

You and we acknowledge and agree that **Apple, and Apple's subsidiaries, are third-party beneficiaries** of these Terms, and that upon your acceptance of these Terms, **Apple will have the right (and will be deemed to have accepted the right) to enforce these Terms against you** as a third-party beneficiary of these Terms.
{{/if}}

---

{{#if has_android_app}}
## 29. Google Play terms (Android apps)

If you download the Service from Google Play, your download and use are also subject to the **Google Play Terms of Service** (<https://play.google.com/intl/en_us/about/play-terms/>). Where required by Google Play's developer policies, in-app purchases must use Google Play Billing for digital goods consumed within the Service.
{{/if}}

---

## 30. Notice to California users

If you are a California resident, you have the following additional rights:

- **California Civil Code § 1789.3** — you may contact the California Department of Consumer Affairs, Consumer Information Division, at 1625 N. Market Blvd., Sacramento, CA 95834, or by telephone at (916) 445-1254 / TDD (916) 928-1227.
- **California Civil Code § 17602 (Automatic Renewal Law)** — for our auto-renewal disclosures and your cancellation right, see [Section 7](#7-subscriptions-billing-and-cancellation).
- **Public-injunctive relief (*McGill v. Citibank*)** — see [Section 23.3](#233-carve-outs).

---

## 31. Notice to EEA, UK, and Swiss users

If you are a consumer resident in the European Economic Area, the United Kingdom, or Switzerland:

- The mandatory consumer-protection laws of your country of residence apply alongside (and prevail over) any inconsistent provision of these Terms.
- You are **not bound by the arbitration agreement** in [Section 23](#23-dispute-resolution-binding-individual-arbitration). Disputes will be heard in the courts of your country of residence, applying the law of your country of residence.
- You have a **14-day right of withdrawal** for distance-sold goods and services under EU Directive 2011/83/EU and equivalent UK/Swiss law — see [Section 9](#9-refunds) for how this applies to digital content.
- **Out-of-court dispute resolution.** EU consumers can use the European Commission's Online Dispute Resolution platform at <https://ec.europa.eu/consumers/odr/>. We are not obliged to participate in such proceedings but we may.
- **Notice of changes.** We will notify you of material changes to these Terms at least 30 days in advance and you can reject the change by ending your use of the Service before the effective date.

---

## 32. Notice to other jurisdictions

**Canada (including Quebec).** The Consumer Protection Acts of your province (including Quebec's Consumer Protection Act, as amended by Loi 25) apply. Subscription, refund, and cancellation rules of your province prevail over any inconsistent provision of these Terms.

**Australia.** The Australian Consumer Law (Sched. 2 to the Competition and Consumer Act 2010 (Cth)) applies. To the extent that consumer guarantees under the ACL apply and cannot be excluded, nothing in these Terms is intended to exclude, restrict, or modify those guarantees. Where ACL allows us to limit liability for failure of a non-major consumer guarantee, we limit liability to (at our option) re-supply of the service, payment of the cost of re-supply, or refund.

**Brazil.** The Code of Consumer Defense (Lei nº 8.078/1990) and the LGPD apply.

**India.** The Consumer Protection Act, 2019 and the DPDPA apply.

**New Zealand.** The Consumer Guarantees Act 1993 applies if you are a consumer.

---

## 33. Export controls and government end users

You may not use, export, or re-export the Service in violation of U.S. or other applicable export-control laws and regulations, including the U.S. Export Administration Regulations (EAR) and sanctions administered by the U.S. Treasury Office of Foreign Assets Control (OFAC). You represent and warrant that (i) you are not located in, and you will not use the Service from, a country subject to a comprehensive U.S. embargo (currently Cuba, Iran, North Korea, Syria, and the Crimea, Donetsk, and Luhansk regions of Ukraine), and (ii) you are not on any U.S. Government list of prohibited or restricted parties (including the SDN List, Denied Persons List, or Entity List).

**Government end users.** The Service is a "commercial item" as defined at 48 C.F.R. § 2.101, consisting of "commercial computer software" and "commercial computer software documentation". Consistent with 48 C.F.R. § 12.212 and 48 C.F.R. §§ 227.7202-1 through 227.7202-4, U.S. Government end users acquire the Service with only those rights set out in these Terms.

---

## 34. Contact us

For any legal question, dispute notice, or other communication regarding these Terms:

- **Email:** [LEGAL_CONTACT_EMAIL]
- **Postal mail:** [ENTITY_LEGAL_NAME], [ENTITY_POSTAL_ADDRESS]
{{#if has_user_content}}- **DMCA / copyright agent:** see [Section 15.1](#151-designated-copyright-agent){{/if}}
{{#if has_arbitration}}- **Arbitration opt-out:** see [Section 25](#25-30-day-opt-out-of-arbitration){{/if}}

---

## 35. Legal disclaimer

*These Terms of Service were prepared with reference to the requirements of the Apple Developer Program Licence Agreement and the Minimum Terms of Developer's End-User Licence Agreement (Schedule 1), Apple App Store Review Guideline 3.1.2 (auto-renewal), the U.S. Federal Arbitration Act (9 U.S.C. §§ 1 *et seq.*), the 2024–2025 mass-arbitration supplementary rules of the American Arbitration Association and JAMS, the federal Restore Online Shoppers' Confidence Act (15 U.S.C. §§ 8401 *et seq.*), the California Automatic Renewal Law as amended by AB-2863 (effective July 1, 2025), the New York Auto-Renewal Law (GBL § 527-a, as amended by S-3008), the auto-renewal laws of Illinois, Oregon, Vermont, and other US states, the Digital Millennium Copyright Act (17 U.S.C. § 512), Section 230 of the Communications Decency Act (47 U.S.C. § 230), the EU Digital Services Act, the EU Consumer Rights Directive (2011/83/EU), the UK Consumer Rights Act 2015, the UK Online Safety Act, the EU AI Act (Regulation 2024/1689), and other applicable consumer-protection and platform-liability laws.*

*These Terms are intended as a starting point. They are **not a substitute for advice from a qualified attorney** licensed in your jurisdiction. Before publishing, please have these Terms reviewed by counsel — particularly if your Service involves health, financial, biometric, children's, gambling, or AI-generated content; if you operate in heavily regulated industries; or if you market in jurisdictions with novel or rapidly evolving consumer-protection regimes.*

*[ENTITY_LEGAL_NAME] is responsible for the accuracy of the disclosures above. Discrepancies between these Terms and our actual practices may be deceptive under the FTC Act § 5 and the consumer-protection laws of the jurisdictions where you have users; please report any you spot to **[LEGAL_CONTACT_EMAIL]**.*
