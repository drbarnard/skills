# Arbitration and disputes reference

The arbitration clause is the highest-stakes drafting decision in any consumer Terms of Service. Get it right and you channel disputes into manageable, individualised proceedings. Get it wrong and you face a class action you can't dismiss, or — worse — a mass-arbitration campaign with hundreds of millions of dollars of provider fees you can't escape.

Load this reference at Phase 6 of the workflow.

---

## 1. Why arbitration

The Federal Arbitration Act (9 U.S.C. §§ 1 *et seq.*) preempts state-law hostility to arbitration. The U.S. Supreme Court has held — repeatedly, including in *AT&T Mobility v. Concepcion* (2011), *American Express v. Italian Colors* (2013), *Epic Systems v. Lewis* (2018), and *Coinbase v. Suski* (2024) — that a pre-dispute arbitration clause with a class-action waiver, drafted with reasonable care, is enforceable in U.S. courts against U.S. consumers and employees.

**What you gain from a good clause:**
- Class actions are replaced by individual arbitration → no aggregate damages, no nationwide settlements
- No jury → arbitrators (typically lawyers) hear claims, often with shorter discovery and lower median awards
- Confidentiality → outcomes don't become precedents that invite copycat claims
- Limited appellate review → finality

**What can go wrong if drafted poorly:**
- Court refuses to compel arbitration → you face class action in court anyway
- Mass arbitration: 5,000+ claims filed at once, each triggering filing/administrative fees of $300–$2,000+ to *you* before any merits hearing → strategic settlement at any price
- McGill v. Citibank-style unenforceability for public-injunctive relief
- EU/UK consumer-law unenforceability against EU/UK consumers

---

## 2. The 2024–2025 mass arbitration overhaul

In response to mass-arbitration campaigns by plaintiffs' firms (Keller Postman, Labaton Sucharow, etc.), both AAA and JAMS adopted new mass-arbitration rules in 2024.

### AAA Mass Arbitration Supplementary Rules (effective January 15, 2024, revised April 2024)

**When they apply:**
- 25 or more consumer/employment demands filed against or on behalf of the same/related parties, OR
- 100 or more non-consumer/non-employment similar demands
- AND representation is consistent or coordinated across cases

**Key features:**
- **Process arbitrator** appointed to resolve administrative issues (jurisdiction, batching, fees, hearing locations, case inclusion/exclusion). Decisions binding on subsequent merits arbitrators.
- **Mandatory global mediation** within 120 days of the answer due date.
- **Attestation requirement:** claimants' counsel must affirm clients consented and entered into the arbitration agreement.
- **New fee schedule:** single initiation fee + smaller per-case fees post-initiation, intended to reduce filing-fee leverage.

**Why this matters for drafting:** AAA's rules apply **automatically** to any case filed under an AAA arbitration agreement. You don't have to opt in.

> Source: [AAA Mass Arbitration Supplementary Rules](https://go.adr.org/2024-mass-arbitration-rules.html); [Duane Morris LLP — 2024 AAA + JAMS Mass Arbitration Rules](https://www.duanemorris.com/alerts/2024_sees_newly_enacted_aaa_jams_arbitration_rules_0724.html).

### JAMS Mass Arbitration Procedures and Guidelines (effective May 1, 2024)

**When they apply:**
- Parties have a pre- or post-dispute written agreement adopting them, **AND**
- 75 or more similar demands (or other amount specified in the agreement)

**Key features:**
- **Process administrator** with authority to batch, stage, or group demands; determinations bind subsequent merits arbitrators (with limited exceptions).
- **Attestation under oath** by claimants' counsel that the demand information is true and correct.
- **Demand requirements:** each demand must include the claimant's residence, email, and a copy of the arbitration agreement.
- **Fee structure:** flat $7,500 filing fee (and $7,500 for counterclaims), regardless of number of cases.

**Why this matters for drafting:** **JAMS rules only apply if the arbitration agreement expressly adopts them.** If your clause sends disputes to JAMS without adopting the Mass Arbitration Procedures, you get standard JAMS rules and may face the same mass-filing fee leverage that prompted these reforms.

> Source: [JAMS — Mass Arbitration Procedures and Guidelines](https://www.jamsadr.com/mass-arbitration-procedures); [Skadden — JAMS Adopts Mass Arbitration Procedures and Guidelines](https://www.skadden.com/insights/publications/2024/05/jams-adopts-mass-arbitration-procedures-and-guidelines).

### NAM (National Arbitration and Mediation) and FedArb

- **NAM** offers consumer arbitration and has built-in mass-arbitration cost-allocation mechanisms; popular with companies seeking to limit per-case fee exposure.
- **FedArb** (Federal Arbitration, Inc.) markets itself for high-stakes commercial and consumer matters with shorter timelines.

**Skill recommendation:** for a consumer app, NAM is often the strategically-strongest provider because of its mass-arbitration handling. AAA is the default and well-understood. JAMS is fine if the mass-arbitration procedures are expressly adopted.

---

## 3. Anatomy of an enforceable arbitration clause

A 2026-best-practice clause includes:

1. **Coverage** — broad ("any dispute, claim, or controversy arising out of or relating to these Terms, the Service, or our relationship")
2. **Delegation** — disputes about validity/scope/enforceability of the arbitration clause itself go to the arbitrator
3. **FAA governance** — recital that the clause is governed by the FAA
4. **Provider + rules** — name the provider and incorporate its current rules
5. **Mass-arbitration procedures** — expressly adopt the provider's mass-arbitration rules
6. **Informal-resolution prerequisite** — 30/60 day notice-and-negotiate period (with statute-of-limitations tolling)
7. **Class-action waiver** — separate, conspicuous, with severability fallback
8. **Jury-trial waiver** — backup if arbitration ever fails
9. **Carve-outs:**
   - Small-claims court (required in most states for enforceability)
   - Injunctive relief for IP/confidentiality (so you can still go to court for theft of code or trade secrets)
   - Public-injunctive relief under California *McGill* (essential for CA consumers)
10. **EEA/UK consumer carve-out** — these jurisdictions bar pre-dispute consumer arbitration; not carving them out can void the clause in those jurisdictions
11. **Procedural mechanics** — documents-only for small disputes, video hearings for larger, fee allocation
12. **30-day opt-out** — strongly recommended; combats unconscionability defenses (Lyft, DoorDash, Uber all use a 30-day opt-out)
13. **Confidentiality**
14. **Severability** — class-waiver-unenforceability severance separate from arbitration-clause severance

---

## 4. The McGill rule (California)

In *McGill v. Citibank, N.A.*, 2 Cal. 5th 945 (2017), the California Supreme Court held that an arbitration agreement that **purports to waive the right to seek public-injunctive relief in any forum** is unenforceable under California public policy.

Many courts (including the Ninth Circuit) extend this to **the entire arbitration agreement** if the public-injunctive-relief waiver is non-severable.

**Drafting cure:** include a *McGill* carve-out — public-injunctive relief is **not** waived; if a court finds it can't be arbitrated, it's severed to a court of competent jurisdiction in California; the **remainder of the arbitration agreement remains enforceable**.

The master template § 23.3 implements this.

---

## 5. Mass-arbitration defense strategies that work in 2026

Beyond just adopting the provider's mass-arb rules, sophisticated clauses can include:

- **Bellwether procedure** — first 5–25 cases proceed as test cases; the rest are stayed; results inform settlement of the rest. AAA's rules already contemplate this.
- **Tiered notice-and-mediation** — require a 60-day notice + 90-day mediation before any arbitration can commence. Reduces the leverage of filing-fee threats.
- **Anti-coordination provisions** — disclose that filings made through "automated, AI-generated, or template processes that fail to identify individual claim factual basis" may be subject to additional vetting (the AAA attestation rule helps here).
- **Mass-arbitration coordination protocol** — explicit batching, joint hearings on common issues, single arbitrator for common questions.
- **Claim eligibility check** — claimants must include attestations and evidence of having used the Service; insufficient attestation → claim screened out by process arbitrator.

**Don't try to be cute.** Some companies have tried "you must use [tiny obscure provider]" or "you must arbitrate in [remote venue]" — these are routinely found unconscionable and voided. The skill should default to mainstream providers (AAA or NAM) and reasonable venues.

---

## 6. Class-action waiver — drafting essentials

The class-action waiver is a separate provision from the arbitration clause itself. It is enforceable under *Concepcion* and *Epic* **only if drafted carefully**:

- **Plain English** — call it a "class action waiver" prominently; don't bury it
- **Notice** — best practice is to label it in ALLCAPS at the start of the section
- **Severability — but not back to court for class arbitration.** If the waiver is found unenforceable, the **whole arbitration provision** is voided, and the dispute proceeds **in court individually** (NOT in class arbitration). Class arbitration is the worst of both worlds and *Stolt-Nielsen v. AnimalFeeds* (2010) and *Lamps Plus v. Varela* (2019) make clear it requires explicit consent.

Master template § 24 implements the proper "waiver unenforceable → individual court action, not class arbitration" fallback.

---

## 7. 30-day opt-out — why include it

A 30-day opt-out doesn't sound like a defense — why would you let users out of arbitration? Three reasons:

1. **Unconscionability defense.** Courts that find arbitration clauses unconscionable often point to the lack of meaningful consent. A 30-day opt-out is treated as evidence that consent was meaningful.
2. **Real opt-out rate is tiny.** Empirical data: Lyft / DoorDash / Uber report opt-out rates well under 0.1%.
3. **Mass-arbitration leverage reduction.** Sophisticated plaintiffs' counsel target companies *without* opt-outs because their clauses are easier to attack on unconscionability grounds.

The master template § 25 implements a 30-day opt-out with clear instructions for the user.

---

## 8. EU/UK/Swiss consumer carve-out

Council Directive 93/13/EEC on unfair terms in consumer contracts has been interpreted by the Court of Justice of the EU to **bar enforcement of pre-dispute mandatory arbitration agreements against consumers** in most circumstances. UK Consumer Rights Act 2015 imposes a similar prohibition. Swiss law is also protective.

**If you don't carve out EU/UK/Swiss consumers, the entire arbitration agreement may be unenforceable in those jurisdictions.** Worse, the carve-out's absence may be evidence of unconscionability in US courts.

The master template § 23.3 and § 31 carve out EEA, UK, and Swiss consumers and route them to local courts under local law.

---

## 9. Common drafting mistakes to avoid

1. **No survival clause for arbitration.** If your "termination" or "general" section is silent, a creative plaintiff may argue arbitration didn't survive termination of the account. Master template § 17.3 lists arbitration among the surviving provisions.

2. **Arbitrator selects venue.** Some providers' default rules pick the venue based on the claimant's residence. If you want venue in your home state, name it.

3. **Choice of law mismatch.** If the arbitration clause says FAA but the Terms say "California law", a court may find the substantive (state) law applies to issues of formation and unconscionability — usually fine, but be deliberate. Master template § 21 uses "[GOVERNING_LAW_STATE] law, without regard to its conflict-of-laws principles, and U.S. federal law to the extent applicable (including the Federal Arbitration Act)".

4. **No delegation clause.** Without a delegation clause, *who* decides whether the arbitration agreement is valid? In the absence of a delegation clause, that question is for a court — and courts are increasingly hostile. **Include a delegation clause.** Master template § 23.1 includes "including the validity, scope, or enforceability of this arbitration agreement itself" in the "Dispute" definition.

5. **Statute of limitations shortening.** Some clauses purport to shorten the SOL to 1 year. Many states (e.g., California, Massachusetts, Florida) prohibit this for consumer contracts. Don't include unless you're prepared to litigate enforceability.

6. **Loser-pays attorneys' fees.** Many states prohibit one-sided attorneys'-fees provisions in consumer arbitration. Default: each side pays its own.

7. **Forum selection that's burdensome.** Requiring a Florida consumer to arbitrate in California has been held unconscionable. Use the consumer's home county or a neutral location.

---

## 10. The state of class-action waivers in 2026

The U.S. Supreme Court continues to enforce class-action waivers paired with arbitration agreements. State legislative pushback is real but limited:

- **California AB 51** (banning mandatory employment arbitration) was held preempted by the FAA in *Chamber of Commerce v. Bonta* (9th Cir. 2023). Preserves the federal pro-arbitration trend.
- **NDAA + EFASASHA** (Ending Forced Arbitration of Sexual Assault and Sexual Harassment Act of 2022) carved out sexual-assault and sexual-harassment claims from pre-dispute arbitration. The skill should reflect this in the arbitration clause:
  > *Notwithstanding any other provision, claims for sexual assault and sexual harassment may be brought in court at the claimant's election, as provided by 9 U.S.C. §§ 401–402.*

Add this carve-out to the master-template arbitration section if relevant for the user's app (most consumer apps with messaging or social features should include it).

---

## 11. Choosing the provider — recommendation matrix

| Factor | AAA | JAMS | NAM | FedArb |
|---|---|---|---|---|
| Recognition / familiarity | Highest | High | Moderate | Low |
| Mass-arbitration rules | Apply automatically at 25+ | Apply only if expressly adopted | Apply automatically with cost allocation | Apply on request |
| Filing fees | Moderate | Moderate (flat $7,500) | Lower per-case | Higher up-front |
| Geographic reach | Best | Good | Good | Limited |
| Roster of arbitrators | Largest | Strong (often retired judges) | Strong | Smaller, specialized |
| Best for | Most consumer apps | Cases requiring sophisticated arbitrators | Mass-arbitration risk apps (subscription, fintech) | Bespoke commercial |

**Default recommendation:** AAA for most consumer apps; NAM for higher-volume/subscription apps where mass-arbitration risk is elevated.

---

## 12. The clause language the master template uses

Master template § 22 (informal resolution), § 23 (arbitration), § 24 (class/jury waiver), § 25 (30-day opt-out), § 27 (severability), § 31 (EU/UK/Swiss carve-out) implement all of the above.

**Drop-in for high-risk apps (subscription, fintech, social with millions of users):** add a `Mass arbitration` subsection within § 23 that expressly adopts the chosen provider's mass-arbitration supplementary rules. Master template § 23.6 does this.

---

## Sources

- [AAA Mass Arbitration Supplementary Rules](https://go.adr.org/2024-mass-arbitration-rules.html)
- [JAMS Mass Arbitration Procedures](https://www.jamsadr.com/)
- [American Bar Association — The Evolution of Mass Arbitration (March 2025)](https://www.americanbar.org/groups/business_law/resources/business-law-today/2025-march/evolution-of-mass-arbitration/)
- [Skadden — JAMS Adopts Mass Arbitration Procedures and Guidelines](https://www.skadden.com/insights/publications/2024/05/jams-adopts-mass-arbitration-procedures-and-guidelines)
- [Duane Morris LLP — 2024 AAA + JAMS Mass Arbitration Rules](https://www.duanemorris.com/alerts/2024_sees_newly_enacted_aaa_jams_arbitration_rules_0724.html)
- [Goodwin — Mass Arbitration Risks Lurking in Consumer Agreements (2025)](https://www.goodwinlaw.com/en/insights/publications/2025/12/insights-technology-cldr-mass-arbitration-the-risk-lurking-in-consumer-agreements)
- *AT&T Mobility v. Concepcion*, 563 U.S. 333 (2011)
- *American Express Co. v. Italian Colors Restaurant*, 570 U.S. 228 (2013)
- *Epic Systems v. Lewis*, 138 S. Ct. 1612 (2018)
- *McGill v. Citibank, N.A.*, 2 Cal. 5th 945 (2017)
- *Coinbase, Inc. v. Suski*, 144 S. Ct. 1186 (2024)
- 9 U.S.C. §§ 401–402 (EFASASHA — sexual assault / harassment carve-out)
