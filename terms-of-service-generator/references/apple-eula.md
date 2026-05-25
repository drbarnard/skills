# Apple EULA reference

Comprehensive reference for Apple's End-User Licence Agreement requirements affecting any iOS, iPadOS, macOS, tvOS, watchOS, or visionOS app distributed through the App Store.

Load this reference whenever the target product is or includes an Apple App Store app.

---

## 1. Default vs. custom EULA — the strategic choice

Apple gives developers two options:

1. **Apple's Standard Licensed Application End User License Agreement** ("Standard EULA") — the default that applies if the developer does not provide their own. Apple's Standard EULA limits Apple's liability to **$50**, governs by **California law**, disclaims all warranties, and grants the user only the narrow rights Apple specifies. See <https://www.apple.com/legal/internet-services/itunes/dev/stdeula/>.

2. **A custom EULA** that the developer submits in App Store Connect (App Information → Custom License Agreement). A custom EULA **must include all of Apple's Minimum Terms** (Schedule 1 to the Developer Program Licence Agreement). If anything in a custom EULA conflicts with Apple's Media Services Terms, the Media Services Terms control as between the user and Apple.

**Recommendation for the skill:** every iOS app should ship a custom EULA. The Standard EULA's $50 liability cap binds Apple, not the developer — relying on it leaves the developer's own liability unbounded. A custom EULA lets the developer set its own cap, arbitration, choice of law, and product-specific terms.

> Source: [Apple Legal — Licensed Application End User License Agreement](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/); [Apple Legal — Minimum Terms of Developer's End-User License Agreement](https://www.apple.com/legal/internet-services/itunes/dev/minterms/).

---

## 2. Apple's 10 Minimum Terms — what every custom EULA must say

Apple's Minimum Terms (Schedule 1 to the Developer Program Licence Agreement) require **every** custom EULA to include these 10 provisions. The skill's master template implements all 10 in Section 28; do not strip them.

### Minimum Term 1 — Acknowledgement
The EULA must acknowledge that:
- **It is between the developer and the end user only, NOT with Apple.**
- The developer (not Apple) is solely responsible for the Licensed Application and the content thereof.
- The EULA may not provide usage rules that conflict with the Apple Media Services Terms.

### Minimum Term 2 — Scope of Licence
The licence granted must be:
- **Non-transferable**
- Limited to use **on Apple-branded products that the end user owns or controls**
- Subject to the Usage Rules in the Apple Media Services Terms (with carve-outs for Family Sharing and Volume Purchase Program)

### Minimum Term 3 — Maintenance and Support
The EULA must state that **the developer (not Apple) is solely responsible** for any maintenance and support services. Apple has **no obligation whatsoever** to furnish maintenance or support.

### Minimum Term 4 — Warranty
The EULA must state that **the developer is solely responsible** for any product warranties, whether express or implied by law, to the extent not effectively disclaimed. For the App Store purchase price, Apple will refund the user if the Licensed Application fails to conform to any applicable warranty; **all other warranty-related liability is the developer's**.

### Minimum Term 5 — Product Claims
The EULA must state that **the developer (not Apple) is responsible for addressing any claims** by the user or any third party relating to the Licensed Application or the user's possession or use of it, including:
- Product liability
- Compliance with any legal or regulatory requirement
- Consumer protection, privacy, or similar legislation
- Claims related to use of HealthKit and HomeKit frameworks (if applicable)

### Minimum Term 6 — Intellectual Property Rights
For any third-party IP infringement claim, **the developer (not Apple)** is solely responsible for the investigation, defence, settlement, and discharge of the claim.

### Minimum Term 7 — Legal Compliance
The end user must represent and warrant that they are:
- Not located in any country subject to a U.S. Government embargo or that has been designated as a "terrorist supporting" country
- Not listed on any U.S. Government list of prohibited or restricted parties

### Minimum Term 8 — Developer Name and Address
The EULA must specify the developer's name and address for end-user inquiries, complaints, and claims.

### Minimum Term 9 — Third-Party Terms of Agreement
The end user must agree to comply with any applicable third-party terms when using the Licensed Application (e.g., a wireless data services agreement, third-party social-network terms).

### Minimum Term 10 — Third-Party Beneficiary
The end user and developer must acknowledge that **Apple and Apple's subsidiaries are third-party beneficiaries** of the EULA, and that **upon acceptance, Apple has the right (and will be deemed to have accepted the right) to enforce the EULA against the end user** as a third-party beneficiary.

**This is the single most-often-missed clause.** Missing it is grounds for App Store rejection (Review Guideline 3.2(a)(viii)). The skill's master template § 28.10 implements it.

> Sources: [Apple Legal — Minimum Terms](https://www.apple.com/legal/internet-services/itunes/dev/minterms/); [Apple Legal — Instructions for Minimum Terms](https://www.apple.com/legal/macapps/minterms/); [Apple Developer Program License Agreement Schedule 1](https://developer.apple.com/support/terms/apple-developer-program-license-agreement/).

---

## 3. Apple's Standard EULA — what it says by default

If you don't provide a custom EULA, Apple's Standard EULA applies. Its key provisions:

- **Licensor:** the App Store recognises the developer as the Licensor for purposes of the EULA, but the EULA is administered by Apple.
- **Scope of Licence:** non-transferable, on Apple-branded products you own or control; no reverse engineering except as permitted by law.
- **Consent to Use of Data:** the developer may collect technical data and related information to facilitate updates, support, and other services.
- **Termination:** automatic if the user fails to comply with terms.
- **External Services:** disclaimer for third-party content.
- **No Warranty:** **"USE OF THE LICENSED APPLICATION IS AT YOUR SOLE RISK."** "AS IS" and "AS AVAILABLE", with all warranties disclaimed to the maximum extent permitted by law.
- **Limitation of Liability:** capped at **US$50**, no liability for incidental / special / indirect / consequential damages.
- **Export Restrictions:** no export to embargoed countries or prohibited parties.
- **Government Use:** the Licensed Application qualifies as "Commercial Items" under FAR / DFARS.
- **Governing Law:** California, Santa Clara County jurisdiction — except for EU/EEA consumers, who get local law and local courts.

**Why this is inadequate for most developers:** the $50 cap binds Apple as Licensor, not the developer. The developer's own liability is unbounded unless they set their own cap in a custom EULA. Also: no arbitration clause, no class-action waiver, no AI clauses, no subscription disclosure, no DMCA process, no DSA notice mechanism. **Use a custom EULA.**

> Source: [Apple Legal — Licensed Application End User License Agreement](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/).

---

## 4. Apple App Store Review Guidelines that affect Terms of Service

The skill should know about these Guidelines because non-compliance is a rejection ground.

### Guideline 1.1 — Safety / Objectionable Content
Apps must not contain content that is offensive, insensitive, upsetting, or in exceptionally poor taste. The ToS should include an "Acceptable Use" section that mirrors this and prohibits CSAM, hate speech, violence, etc.

### Guideline 3.1 — Payments
- **3.1.1** — In-app purchases of digital content/services *consumed within the app* must use Apple's In-App Purchase system; ToS must reflect that Apple is the merchant of record for IAP transactions.
- **3.1.2** — **Auto-renewing subscriptions** require specific disclosures: subscription title, length, price, what's included, links to your Privacy Policy and Terms of Use. The user must clearly see the auto-renewal nature at sign-up. **The ToS must include these disclosures and cannot contradict the Apple-displayed subscription terms.**
- **3.1.3** — "Reader" apps (e.g., magazines, news, audiobooks) may link out to external account creation under certain conditions.
- **3.1.5** — Cryptocurrency is restricted.

### Guideline 3.2 — Other Business Model Issues
- **3.2(a)(viii)** — The EULA must include the Apple third-party-beneficiary clause (see Minimum Term 10 above).

### Guideline 5.0 — Legal
- **5.1** — Privacy (separate from ToS but related; see the privacy-policy-generator skill)
- **5.2** — Intellectual property — your app must respect others' IP
- **5.3** — Gaming, gambling, contests — special rules
- **5.4** — VPN Apps — special rules
- **5.6** — Developer code of conduct
- **5.7** — Mining — restricted

### Guideline 4.8 — Sign in with Apple
If you offer third-party sign-in (Google, Facebook, etc.), you must also offer Sign in with Apple. The ToS should disclose the authentication providers in use.

> Source: [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).

---

## 5. The Apple Developer Program Licence Agreement — what binds you

When you join Apple's Developer Program, you sign the **Apple Developer Program Licence Agreement** ("DPLA"). The DPLA's Schedule 1 is the Minimum Terms (see Section 2). Other relevant Schedules:

- **Schedule 2** — for paid apps and in-app purchases
- **Schedule 3** — for News Publisher Agreement participants
- **Schedule of Pre-Approved Permissions** — for what's available in Health Records, etc.

The DPLA changes periodically. Always check <https://developer.apple.com/support/terms/> for the current version. **If you have not signed Schedule 2, you cannot sell paid apps or in-app purchases.**

---

## 6. App Store Connect — where the EULA goes

In App Store Connect:
1. Navigate to **My Apps → [your app] → App Information**
2. Scroll to **General → License Agreement**
3. Either keep **Apple's Standard License Agreement** (the default) or click **Custom License Agreement** to provide your own
4. Custom EULA is shown to the user on the App Store product page and accessible from the app listing

**Apple does not host the URL for you.** If you want the custom EULA to be browsable, host it at a public HTTPS URL (e.g., `https://[domain]/terms`) and link from the app's settings / footer in addition to providing the text to App Store Connect.

---

## 7. iOS-specific ToS clauses checklist

Whenever the skill generates a ToS for an iOS app, include:

- [ ] **All 10 Apple Minimum Terms** — § 28 of master template
- [ ] **Apple third-party-beneficiary clause** — § 28.10 (most-missed)
- [ ] **Subscription auto-renewal disclosure** matching Apple's required disclosures (Review Guideline 3.1.2) — § 7
- [ ] **App Store as merchant of record** for IAP — § 7.9
- [ ] **Apple's refund procedure** referenced — § 9
- [ ] **Account deletion in-app** (Guideline 5.1.1(v)) — referenced in § 3.3 of ToS, more detail in privacy policy
- [ ] **Sign in with Apple** disclosure if offered
- [ ] **HealthKit / HomeKit** product-claim references (Minimum Term 5) — if applicable

---

## 8. Pre-flight checklist for iOS-app ToS

When the skill generates a ToS for an iOS app, include in CHECKLIST.md:

- [ ] Host the ToS at a publicly accessible HTTPS URL (e.g., `https://[domain]/terms`)
- [ ] In App Store Connect → App Information → General → License Agreement, paste either the URL or the full text under "Custom License Agreement"
- [ ] Link the ToS from inside the app (Settings → About → Terms of Service, plus during onboarding/registration)
- [ ] If using subscriptions, ensure App Store Connect subscription metadata (title, length, price, content) matches the ToS
- [ ] If you offer third-party sign-in, also offer Sign in with Apple per Guideline 4.8
- [ ] Implement in-app account deletion per Guideline 5.1.1(v); link the ToS § 3.3 deletion path to the actual flow

---

## Sources

- [Apple Legal — Licensed Application End User License Agreement (Standard EULA)](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)
- [Apple Legal — Minimum Terms of Developer's End-User License Agreement](https://www.apple.com/legal/internet-services/itunes/dev/minterms/)
- [Apple Legal — Instructions for Minimum Terms](https://www.apple.com/legal/macapps/minterms/)
- [Apple Developer Program Licence Agreement](https://developer.apple.com/support/terms/apple-developer-program-license-agreement/)
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [App Store Connect — Provide a custom license agreement](https://developer.apple.com/help/app-store-connect/manage-app-information/provide-a-custom-license-agreement/)
