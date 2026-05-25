# DMCA reference

The Digital Millennium Copyright Act, 17 U.S.C. § 512, gives online service providers ("OSPs") **safe-harbor protection from copyright-infringement liability** for user-generated content — IF the OSP follows the prescribed procedure exactly.

Load this reference whenever the user's product hosts, displays, or transmits content uploaded or contributed by users.

---

## 1. The four DMCA safe harbors (§ 512(a)–(d))

§ 512 creates four distinct safe harbors:

- **§ 512(a) — Transitory digital network communications** (passing data through pipes; ISPs)
- **§ 512(b) — System caching**
- **§ 512(c) — Information residing on systems or networks at direction of users** (the main UGC safe harbor)
- **§ 512(d) — Information location tools** (search, directories)

Most consumer apps that host user content rely on **§ 512(c)**. Its requirements are below.

---

## 2. § 512(c) — what's required to stay protected

To qualify for the § 512(c) safe harbor, the OSP must:

1. **Have no actual knowledge** of infringing material; not be aware of facts or circumstances from which infringing activity is apparent ("red flag" knowledge); and upon obtaining knowledge or awareness, **act expeditiously to remove or disable** access to the material
2. **Not receive a financial benefit directly attributable to the infringing activity** in a case in which the service provider has the right and ability to control such activity
3. **Upon notification of claimed infringement** (a compliant DMCA notice — see § 3 below), respond expeditiously to remove or disable access
4. **Designate an agent** to receive notifications (see § 4 below), publish the agent's contact information on the service, **AND register the designated agent with the U.S. Copyright Office**
5. **Adopt and reasonably implement** a **repeat-infringer policy** that terminates accounts of users who are repeat infringers, and inform users of the policy

**All four conditions must be met** to preserve safe-harbor immunity.

> Sources: [Section 512 of Title 17 — U.S. Copyright Office](https://www.copyright.gov/512/); [Library of Congress — DMCA Safe Harbor Provisions for Online Service Providers](https://www.congress.gov/crs-product/IF11478).

---

## 3. What a valid DMCA takedown notice must contain

A complainant submitting a DMCA notice must provide:

1. **A physical or electronic signature** of a person authorised to act on behalf of the copyright owner
2. **Identification of the copyrighted work** claimed to be infringed (or a representative list if multiple works at one site)
3. **Identification of the material that is claimed to be infringing**, with information reasonably sufficient to permit the OSP to locate the material (e.g., a URL)
4. **Contact information** for the complainant — address, telephone number, email
5. **A statement of good-faith belief** that the use is not authorised by the copyright owner, its agent, or the law
6. **A statement of accuracy** — that the information in the notification is accurate, and **under penalty of perjury**, that the complainant is authorised to act on the copyright owner's behalf

**Substantially compliant notices trigger § 512(c)(3) obligations.** Non-compliant notices do not (and the OSP isn't required to remove based on them).

The master template § 15.1 lists these requirements for the complainant to include.

---

## 4. The designated agent

Every OSP claiming § 512 safe harbor **must designate an agent** to receive DMCA notices.

### Registration

- Register at <https://www.copyright.gov/dmca-directory/> (the U.S. Copyright Office DMCA Designated Agent Directory)
- **Fee: $6 at registration + $6 per renewal**, every 3 years
- **Failure to register means the safe harbor is forfeited** (the agent must be both on the OSP's site AND in the Copyright Office directory)

### What to put on the site

Publish the agent's contact info on the OSP's site in a place reasonably accessible (typically: linked from the footer, from the ToS, and on a `/dmca` page). Must include:
- Name (can be a role like "Copyright Agent" — doesn't have to be an individual)
- Postal address
- Telephone number
- Email address

### What to put in the ToS

Include the designated agent info in the ToS DMCA section (master template § 15.1).

---

## 5. Takedown procedure

Upon receiving a substantially-compliant notice:

1. **Expeditiously remove or disable** access to the allegedly infringing material
2. **Notify the user** who posted the material that it has been removed or disabled
3. If the user submits a counter-notice (see § 6 below), **forward the counter-notice to the complainant** and **wait 10 to 14 business days** before restoring the material, unless the complainant notifies you they have filed a court action

"Expeditiously" is not defined but courts have read it strictly — within hours to a few days for routine notices.

---

## 6. Counter-notice procedure

If the user whose content was removed believes it was a mistake or misidentification, they may submit a counter-notice including:

1. **A physical or electronic signature** of the user
2. **Identification of the material** that was removed and the location where it appeared
3. **A statement under penalty of perjury** that the user has a good-faith belief that the removal was a mistake or misidentification
4. **The user's name, address, and telephone number**, and a statement that:
   - The user consents to the jurisdiction of the federal district court for the user's address (or, for users outside the U.S., the Northern District of California)
   - The user will accept service of process from the person who filed the original notice

Upon receiving a compliant counter-notice, the OSP:
1. **Forwards the counter-notice to the original complainant**
2. **Repost the material no less than 10 and no more than 14 business days** after receipt of the counter-notice, **unless the complainant notifies the OSP that they have filed a court action** seeking to restrain the user from infringing

The master template § 15.2 implements this.

---

## 7. Repeat-infringer policy

§ 512(i)(1)(A) requires the OSP to:

> "[Adopt and reasonably implement, and inform subscribers and account holders of the service provider's system or network of, a policy that provides for the termination in appropriate circumstances of subscribers and account holders of the service provider's system or network who are repeat infringers]"

**This is the most-litigated DMCA requirement.** Cases (*BMG v. Cox*, *UMG v. Grande Communications*) have held that the safe harbor is forfeited if the OSP doesn't actually terminate accounts of users who have repeatedly been the subject of DMCA notices.

**What "reasonably implement" means:**
- Track DMCA notices against each user
- Define a threshold (e.g., 3 strikes; this is not specified in the statute, but most OSPs use 3)
- Actually terminate users who exceed the threshold
- Inform users of the policy (in the ToS — master template § 15.3 does this)

---

## 8. Misuse — § 512(f)

Submitting a DMCA notice or counter-notice with **knowing material misrepresentation** can subject the submitter to liability for damages, including costs and attorneys' fees, incurred by the alleged infringer, by the copyright owner, or by any service provider injured by the misrepresentation.

The master template § 15.4 puts users on notice.

> Source: *Lenz v. Universal Music Corp.*, 815 F.3d 1145 (9th Cir. 2016) (the "Dancing Baby" case) — held that copyright owners must consider fair use before sending takedown notices.

---

## 9. Standard Technical Measures (§ 512(i)(1)(B) + (i)(2))

To qualify for safe harbor, the OSP must also **accommodate and not interfere with "standard technical measures"** used by copyright owners to identify or protect works. As of 2026, no "standard technical measures" have been formally agreed under § 512(i)(2), but content-recognition systems (YouTube Content ID, Audible Magic) are de-facto standards for large platforms.

For most consumer apps, this isn't a drafting issue — but at scale, OSPs that block legitimate fair-use content via overzealous fingerprinting can find themselves outside the safe harbor.

---

## 10. Subpoena process — § 512(h)

A copyright owner can subpoena an OSP under § 512(h) for the identity of an alleged infringer. The OSP must respond expeditiously. The ToS should not promise users that we will resist all subpoenas (we won't — we'll comply with valid legal process). The privacy policy and ToS should both note that we comply with valid legal process.

---

## 11. International equivalents — not the DMCA, but comparable

- **EU — Article 17 of the Digital Single Market Directive (2019/790)** — for "online content-sharing service providers", obligation to make best efforts to obtain authorisation for user-uploaded works, and notice-and-stay-down procedures. Implemented in EU member states by 2021.
- **EU — Article 14 of the e-Commerce Directive (2000/31/EC)** — host-provider safe harbor; replaced for many platforms by the DSA (see `user-content-and-moderation.md`)
- **UK — Online Safety Act 2023** — separate framework focused on illegal and harmful content rather than copyright
- **Canada — Notice-and-Notice (Copyright Act § 41.25–41.27)** — OSP forwards notices to users but isn't required to remove
- **Australia — Copyright Act § 116AC–AJ** — safe harbor for "carriage service providers" (narrower than § 512)

For a US-based app with international users, the **US DMCA procedure** is the gold standard; the ToS should describe the US procedure and add brief notes about local laws as needed.

---

## 12. Mandatory ToS clauses for any UGC platform

Whenever the product hosts user content, the ToS MUST include:

- [ ] **Designated agent contact** with name, postal address, phone, email (master template § 15.1)
- [ ] **Notice requirements** for the complainant (the 6-element list — master template § 15.1)
- [ ] **Counter-notice procedure** (master template § 15.2)
- [ ] **Repeat-infringer policy** disclosure (master template § 15.3)
- [ ] **§ 512(f) misuse warning** (master template § 15.4)

Also include in the user-content section (master template § 6):
- [ ] User's representation that they own or have rights to all content they submit
- [ ] User's licence to the OSP to host/display/transmit/etc. the content
- [ ] OSP's right (not obligation) to moderate
- [ ] OSP's clarification that it does not pre-screen all content

---

## 13. Pre-flight checklist for UGC platforms

Whenever the skill generates a ToS that includes user content, include in CHECKLIST.md:

- [ ] **Register the DMCA designated agent** at <https://www.copyright.gov/dmca-directory/> ($6 + $6/year)
- [ ] **Publish the agent's contact info** on a dedicated page (`/dmca` or `/copyright`) linked from the site footer and the ToS
- [ ] **Set up a monitored inbox** for DMCA notices (e.g., `copyright@[domain]`)
- [ ] **Build a tracking system** for DMCA notices against each user (for the repeat-infringer policy)
- [ ] **Define and document the repeat-infringer threshold** (typically 3 strikes within a defined period)
- [ ] **Train support staff** on the takedown and counter-notice procedure (10–14 business day window)
- [ ] **Calendar the every-3-years renewal** of the Copyright Office designated agent registration

---

## Sources

- [17 U.S.C. § 512 — full text](https://www.copyright.gov/title17/92chap5.html#512)
- [U.S. Copyright Office — Section 512 Resources](https://www.copyright.gov/512/)
- [U.S. Copyright Office — Designated Agent Directory](https://www.copyright.gov/dmca-directory/)
- [Congressional Research Service — DMCA Safe Harbor Provisions (IF11478)](https://www.congress.gov/crs-product/IF11478)
- [Fenwick — DMCA Safe Harbor Q&A](https://assets.fenwick.com/legacy/FenwickDocuments/DMCA-QA.pdf)
- *Lenz v. Universal Music Corp.*, 815 F.3d 1145 (9th Cir. 2016)
- *BMG Rights Management v. Cox Communications*, 881 F.3d 293 (4th Cir. 2018)
- *UMG Recordings v. Grande Communications*, No. 22-50914 (5th Cir. 2024)
