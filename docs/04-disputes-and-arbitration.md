# 04 — Dispute Resolution, Swiss Rules Cost Calibration & Adjudication Commentary

> **Status:** `v0.9-RFC` | `WORKING DRAFT — NOT FOR PRODUCTION USE — NOT LEGAL ADVICE`  
> **Author:** Ewa Winarska-Rybska, attorney-at-law (adwokat, Poland) | **License:** CC BY 4.0  
> **Primary-source verification date:** 22 December 2026 (Swiss Arbitration Centre `Swiss Rules 2021`, Fedlex `SR 291 IPRG`, `SR 272 ZPO`)

---

## 1. The Structural Challenge of Agentic Disputes

Agentic commerce combines high transaction volume, modest unit values, cross-border counterparties, and machine-speed execution. No single forum fits every claim size:
- Below `CHF 5,000`, formal litigation or arbitration costs exceed the amount in dispute.
- Between `CHF 5,001` and `CHF 30,000`, institutional international arbitration creates an economic dead zone because fixed entry fees dwarf the claim.
- Above `CHF 30,000`, cross-border enforceability under the **New York Convention** and documents-only procedural efficiency make Swiss-seated expedited arbitration superior.

---

## 2. Verified `Swiss Rules 2021` Cost Schedule (`Appendix B`) & Calibration

Direct verification of the [Swiss Rules of International Arbitration (2021)](https://www.swissarbitration.org/wp-content/uploads/2024/09/Swiss-Arbitration-Centre_International-Swiss-Rules-2021-EN.pdf) (administered by the **Swiss Arbitration Centre** — replacing the pre-2021 *Swiss Chambers' Arbitration Institution*) confirms:
- **Expedited Procedure (`Article 42`):** Applies automatically where the amount in dispute does not exceed **`CHF 1,000,000`** (sole arbitrator, award rendered within **6 months** from transmission of the file).
- **Hard Minimum Entry Outlay (`Appendix B`):**
  - Non-refundable **Registration Fee**: **`CHF 4,500`** (for amounts in dispute up to `CHF 2,000,000`);
  - **Provisional Deposit** for a sole arbitrator: **`CHF 6,000`**;
  - **Minimum upfront outlay:** **`CHF 10,500`** (note: Administrative Costs are `CHF 0` for disputes `CHF 0–300,000`; sole arbitrator fee scale for `0–300,000 CHF`: min. `4%`, max. greater of `CHF 15,000` or `12%`).

### Calibrated Three-Tier Dispute Ladder (`v0.9-RFC`)
To eliminate the `Appendix B` cost trap, `Geschäftsbedingungen` `Ziff. 9`, `Systemreglement` `§ 10`, and `Clause A-6` implement three calibrated tiers:
1. **Tier 1 — Internal Complaint Procedure (`<= CHF [5,000]`):** Fast, low-friction internal review; the Company's decision binds the Company unilaterally but does **not** bind the counterparty (avoiding enforceability and consumer-law objections).
2. **Tier 2 — Ordinary State Courts (`<= CHF [30,000]`):** Unresolved disputes up to `CHF [30,000]` (including unresolved Tier 1 complaints) are routed to the exclusive jurisdiction of the ordinary state courts at the Company's seat in Switzerland under the **simplified procedure (`Art. 243 Abs. 1 ZPO`)**, where court costs remain proportionate to claim size.
3. **Tier 3 — Expedited Arbitration (`> CHF [30,000]`):** Disputes above `CHF [30,000]` go to arbitration under the Swiss Rules of International Arbitration of the **Swiss Arbitration Centre** (sole arbitrator, expedited procedure `Art. 42`, documents-only default, seat `[Zurich / Zug]`, explicit language selection `[English / German]`).

---

## 3. Preserving Chapter 12 IPRG as *Lex Arbitri*

All governing-law clauses (`§ 10 Abs. 1`, `Ziff. 8.1`, `Clause A-6(1)`, and `legal-context.json`) exclude **only conflict-of-laws rules** (*Kollisionsrecht / Verweisungsnormen des IPRG*) and the **CISG** — **never** the IPRG as a whole. Excluding the IPRG wholesale would risk inadvertently excluding **Chapter 12 IPRG (`Art. 176 ff. IPRG`)**, which serves as the *lex arbitri* for Swiss-seated international arbitration.

---

## 4. Human Arbitrator Boundary

Consistent with Chapter 12 IPRG due-process guarantees and New York Convention public-policy standards, AI tools may assist with triage, document summarisation, and case management, but **only a human arbitrator renders and signs the arbitral award**.

---

## 5. Commentary: Optional Adjudication Clause (Moved Out of Normative Text)

Earlier internal drafts considered an optional UNCITRAL-inspired fast-track adjudication clause (modelled on the Swiss delegation's proposal to UNCITRAL Working Group II, 54th session, converting a rapid adjudicator's decision into a binding arbitral award unless challenged within 30 days).

Following the `v0.9-RFC` pre-release adversarial audit, this clause has been **deliberately removed from the normative templates** (`Systemreglement` and `Geschäftsbedingungen`) for two decisive reasons:
1. **No statutory enforceability title:** Under Swiss debt-enforcement law, a private adjudicator's decision is **not** an enforceable title (*definitiver Rechtsöffnungstitel*) under **`Art. 80 SchKG`**, nor is it an arbitral award enforceable under Chapter 12 IPRG or the New York Convention unless embedded in a full institutional arbitration framework.
2. **Missing procedural machinery:** An effective adjudication clause requires an appointing authority, procedural rules, fee schedule, and formal award-conversion mechanism — none of which should be improvised in a one-sentence bracketed clause.

Practitioners wishing to experiment with contractual adjudication should incorporate an established institutional adjudication rule set separately rather than using an ad hoc clause.
