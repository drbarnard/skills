# Claude Code skills

Two [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) skills for shipping consumer apps with their legal pages in order.

## `privacy-policy-generator`

Generate a comprehensive, 2026-era privacy policy for an iOS app, web app, SaaS, or any consumer-facing product.

The skill walks through a structured interview and produces a Markdown `PRIVACY.md` (plus a companion `CHECKLIST.md`) that satisfies:

- Apple's App Privacy Details / Privacy Nutrition Labels (App Store Connect)
- Apple's Privacy Manifest (`PrivacyInfo.xcprivacy`) requirements
- Google Play's Data Safety form
- GDPR + UK GDPR + Swiss revFADP
- All US state comprehensive privacy laws in effect (CA CCPA/CPRA, VA, CO, CT, UT, TX, OR, MT, IA, TN, IN, KY, RI, MD, NJ, NH, DE, NE, MN, FL — plus CalOPPA, Shine the Light, NV SB 220, Washington My Health My Data, Illinois BIPA, etc.)
- COPPA + the 2025 amendments (children's privacy)
- LGPD (Brazil), PIPEDA + Quebec Law 25 (Canada), Australia APP, NZ Privacy Act, Japan APPI, South Korea PIPA, China PIPL, India DPDPA, South Africa POPIA, UAE PDPL
- 60+ third-party SDK disclosures (analytics, attribution, advertising, push, AI/LLM, payment, support)

Use when you're writing or updating any privacy policy. Skill includes interview phases for entity identification, user geography + jurisdictions, data categories, third-party SDKs, special-category triggers (health, biometric, children, financial, AI), and a final compliance checklist.

## `terms-of-service-generator`

Generate a comprehensive, legally-defensible Terms of Service for an iOS app, web app, SaaS, or any consumer-facing product.

The skill walks through a structured interview and produces a Markdown `TERMS.md` that satisfies:

- Apple's Minimum EULA Terms (all 10 mandatory provisions, including the often-missed third-party-beneficiary clause)
- The 2024–2025 AAA and JAMS mass-arbitration rules
- The federal Restore Online Shoppers' Confidence Act (ROSCA)
- California's Automatic Renewal Law as amended by AB-2863 (effective July 2025)
- The DMCA § 512 notice-and-takedown framework (if user-generated content)
- The EU Digital Services Act (if UGC and EU users)
- Modern AI-product clauses (output ownership, accuracy disclaimer, training opt-out)
- Section 230 protections, class-action waivers, 30-day arbitration opt-outs
- Regional consumer-protection carve-outs (EU/UK/Swiss, Canada/Quebec, Australia, Brazil, India, etc.)

Use when you're writing or updating any user-facing legal document for an app or product. The skill includes a "Phase 0.5" audit mode that performs a structured gap analysis against an existing ToS before starting the interview, so updates are targeted rather than full rewrites.

---

## Installing

Drop either skill into your local Claude Code skills directory:

```bash
cp -R privacy-policy-generator ~/.claude/skills/
cp -R terms-of-service-generator ~/.claude/skills/
```

The skills will then appear in Claude Code's available-skills list and trigger automatically when their description matches a user request (or via explicit invocation, e.g., `/privacy-policy-generator`, `/terms-of-service-generator`).

## License

Public domain ([The Unlicense](https://unlicense.org/)) — see [LICENSE](./LICENSE). Use it, fork it, sell it, claim you wrote it, do whatever you want. No attribution required.
