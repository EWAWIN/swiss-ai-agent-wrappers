# Release Checklist — `TECH-01 / swiss-ai-agent-wrappers` (`v0.9-RFC`)

**Prepared:** 22 December 2026  
**Target status:** Pre-GitHub final review package for Ewa Winarska-Rybska (*attorney-at-law / adwokat, Poland*)  
**Remote push status:** **NOT PUSHED** (local package & `.zip` only, pending author sign-off)

---

## 1. Mandatory P0 Fixes (Wieczny Krytyk Pre-Release Audit)

| # | Requirement | Status | Where Applied |
| --- | --- | --- | --- |
| 1 | `BGFA`-safe author footer: `Ewa Winarska-Rybska, attorney-at-law (adwokat, Poland)` (no `Switzerland`) | **DONE** | `README.md`, all templates, all `docs/`, `pl/` |
| 2 | Official institution name **Swiss Arbitration Centre** (replacing the pre-2021 chambers name), unambiguous language `[Englisch / Deutsch]` / `[English / German]`, cost-trap fix (`<= CHF 5 000` internal complaint, `<= CHF 30 000` state courts `Art. 243 Abs. 1 ZPO`, `> CHF 30 000` Swiss Rules `Art. 42`) | **DONE** | `03-geschaeftsbedingungen.de.md` Ziff. 9, `02-systemreglement.de.md` § 10, `clauses-A1-A9-and-directive.en.md` Clause A-6, `docs/04-disputes-and-arbitration.md` |
| 3 | Optional adjudication removed from normative text to commentary with `Art. 80 SchKG` explanation | **DONE** | Removed from `Ziff. 9` & `§ 10`; documented in `docs/04-disputes-and-arbitration.md` & commentary notes |
| 4 | No wholesale IPRG exclusion; precise exclusion of conflict-of-laws rules (*Kollisionsrecht / Verweisungsnormen des IPRG*) & CISG preserving Chapter 12 IPRG as *lex arbitri* | **DONE** | `§ 10 Abs. 1`, `Ziff. 8.1`, `Clause A-6(1)`, `README.md`, `schemas/legal-context.schema.example.json` |
| 5 | Threshold-free `Art. 9 GwV` (money/value transmission) included alongside `Art. 7 GwV` | **DONE** | `Internal Directive (vii)`, `Systemreglement` `§ 9 Abs. 4`, `docs/01-introduction-and-three-lights.md`, `README.md` Quickstart |
| 6 | Deterministic Transaction Commit Gate restricted solely to structured, pre-approved templates/schemas; free text & counterparty terms escalate to mandatory human release | **DONE** | `§ 4 Abs. 3`, `§ 5 Abs. 1`, `Ziff. 3.2`, `Clause A-3(2)`, `Internal Directive (ii)`, `README.md` |
| 7 | Post-suspension completion limited to **`rechtswirksam abgeschlossene` / `validly concluded`** transactions (not *angebahnte / initiated*), carving out sanctions hits & counterparty manipulation (*prompt injection*) | **DONE** | `Ziff. 7.2`, `§ 11 Abs. 3`, `Clause A-7(2)` |
| 8 | Evidentiary clause cleaned of *widerlegbare Vermutung* contradiction; **`Anscheinsbeweis`** (`Art. 157 ZPO`) tied to counterparty-held signed hash receipts or independent external timestamping | **DONE** | `Ziff. 5.1–5.2`, `§ 7 Abs. 1`, `Clause A-4(1)`, `docs/02-dogmatic-foundation.md` |
| 9 | Consistency & `README.md` polish: added `Kündigungsfristen > [3 Monate]` / `notice periods exceeding [3 months]` to `Ziff. 3.3(d)` & `Clause A-2(1a)(d)`; labelled Model Articles as `draft Swiss GmbH articles (pre-notarial RFC)`; replaced empty SHA-256 with `<SHA256_HEX_OF_PUBLISHED_TERMS_PDF>`; added RFC warning under Quickstart heading | **DONE** | `Ziff. 3.3(d)`, `Clause A-2(1a)(d)`, `README.md`, `schemas/legal-context.schema.example.json` |

---

## 2. Primary-Source Verification Corrections (Fedlex / FINMA / SAC / Sejm ELI, 2026-12-22)

| # | Correction | Status | Where Applied |
| --- | --- | --- | --- |
| V1 | `Art. 727a Abs. 2 zd. 2 & Abs. 2bis OR` (prospective opting-out only, filing before financial year start, prior-year accounts attached — in force 1.01.2025) | **DONE** | `01-musterstatuten.de.md` (Art. 7 commentary), `docs/01`, `docs/05` |
| V2 | `Art. 9 GwV` (threshold-free money/value transmission) | **DONE** | `§ 9 Abs. 4`, `Internal Directive (vii)`, `docs/01`, `docs/05`, `README.md` |
| V3 | `FINMA-RS 2011/1` (Stand 4.11.2020), `TJPG` & revised `GwG` (`Art. 2 Abs. 3bis–3ter`) in force 1.10.2026, `FINMA-Aufsichtsmitteilung 06/2026` (10.11.2026), revised `GwV-FINMA` entering into force 1.01.2027 | **DONE** | `docs/01-introduction-and-three-lights.md`, `docs/05-statutory-verification-table.md`, `docs/06-bibliography.md` |
| V4 | `Swiss Rules 2021` `Art. 42` & `Appendix B` (`CHF 4,500` Registration Fee + `CHF 6,000` Provisional Deposit = `CHF 10,500`) | **DONE** | `docs/04-disputes-and-arbitration.md`, `docs/05`, `Ziff. 9`, `§ 10`, `Clause A-6` |
| V5 | Polish ELI official gazettes (`KC` t.j. Dz.U. 2026 poz. 795, `KSH` t.j. Dz.U. 2024 poz. 18 ze zm. incl. `art. 300^1` & `300^3 § 1`, `uAML` t.j. Dz.U. 2025 poz. 644 ze zm., `uUP` t.j. Dz.U. 2026 poz. 623 ze zm.) | **DONE** | `pl/01-analiza-porownawcza-polska.md`, `docs/05`, `docs/06` |

---

## 3. Editorial Decisions Implemented

- **Regulation title:** Kept **`Systemreglement`**, with preamble subtitle *Organisationsreglement für den Einsatz autonomer Systeme gemäss Art. 810 OR*.
- **Foreign-currency share capital (`Musterstatuten` Art. 3):** Moved out of main statutory text into commentary/footnote (`GBP, EUR, USD, JPY` only under `Art. 45a / Anhang 3 HRegV`, no stablecoins).
- **Adjudication & `CHF 5 000` threshold:** Adjudication moved to commentary (`docs/04`); `CHF 5 000` retained solely for internal complaints, state courts up to `CHF 30 000`, Swiss Rules above `CHF 30 000`.
- **Swiss legal German convention:** Zero `ß` across all German normative files (`templates/variant-b-gmbh/*.de.md`).


## License (dual-licensing)
- [x] `LICENSE`: dual-licensing header + full official CC BY 4.0 Legal Code (`docs/`, `templates/`, `pl/`, `README.md`).
- [x] `schemas/LICENSE-CC0`: full official CC0 1.0 Universal Legal Code (`schemas/` - JSON schemas/examples; `/.well-known/legal-context.json` deployable without attribution overhead).
- [x] README License section updated accordingly.
