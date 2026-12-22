# swiss-ai-agent-wrappers

> **⚠️ `v0.9-RFC` — REQUEST FOR COMMENTS | WORK IN PROGRESS | NOT FOR PRODUCTION USE | NOT LEGAL ADVICE**  
> This repository publishes a working legal-tech standard (**`v0.9-RFC`**) for public consultation with Swiss lawyers, notaries, commercial register practitioners, arbitration counsel, and AI builders. It is **not** legal advice and must **not** be deployed in production without independent Swiss legal counsel and notarial review.

**Author:** Ewa Winarska-Rybska, attorney-at-law (adwokat, Poland)  
**License:** Dual - [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (docs, analysis, templates) + [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) (`schemas/`)  
**Verification Date:** 22 December 2026 (Swiss primary sources verified against Fedlex, FINMA, and Swiss Arbitration Centre; Polish comparative sources verified against Sejm ELI/ISAP)

---

## Why This Standard Exists

Autonomous AI agents already negotiate, place orders, and trigger payments — yet under Swiss law (and virtually all other legal systems), an AI agent has **no legal personality**. It cannot hold assets, enter into contracts in its own right, or be validly served with process.

Protocols such as the **Legal Context Protocol (LCP)** make the legal terms of an agentic transaction *machine-discoverable*. This Standard supplies what no protocol can provide on its own: **the legal wrapper itself** — a registered Swiss legal entity, a human accountability anchor resident in Switzerland, a valid service address, and an auditable corporate-and-contractual governance stack built entirely *de lege lata* under existing Swiss law.

> **Core thesis:** *LCP makes the legal wrapper of a transaction discoverable; this Standard supplies the wrapper itself.*

---

## Scope of `v0.9-RFC` & Roadmap

### Included in `v0.9-RFC`
- **Variant A — Enterprise Agent (no separate vehicle):**  
  Nine model clauses (`Clauses A-1 to A-9`, EN) for existing companies deploying AI agents under ordinary attribution rules (Art. 32 ff., Art. 101 CO), plus an accompanying **Internal Directive** documenting management's three *curae* (*cura in eligendo, instruendo et custodiendo*).
- **Variant B — Dedicated Swiss GmbH Wrapper (reference architecture):**  
  - **Model Articles of Association (`Musterstatuten`, DE):** draft Swiss GmbH articles (pre-notarial RFC, Art. 1–9) featuring a single innovation clause (Art. 6) anchoring attribution, the non-organ boundary, and unassignable board oversight (Art. 809, 810, 814 CO).
  - **System Regulations (`Systemreglement`, DE):** board-level governance regulation (*Organisationsreglement für den Einsatz autonomer Systeme gemäss Art. 810 OR*, §§ 1–12) amendable without a notary, covering permitted transaction catalogues, quantitative caps, deterministic Transaction Commit Gate (restricted to structured, pre-approved templates), Contract Risk Classes, Sub-Agent prohibition, Model Change Rule (*no inherited autonomy*), Payee Verification, SECO sanctions screening, Knowledge Event escalation SLAs, Prompt Injection kill-switch, and Complete De-authorisation.
  - **External Transaction Terms (`Geschäftsbedingungen`, DE + EN overview):** counterparty-facing terms binding third parties to the published External Authority Registry (`ACTIVE / SUSPENDED / REVOKED`), hash-chained transaction log prima facie evidence (*Anscheinsbeweis* backed by signed hash receipts / independent timestamping), Agent-to-Agent precedence rule, Swiss law (excluding conflict-of-laws rules & CISG while preserving Chapter 12 IPRG as *lex arbitri*), and the calibrated three-tier dispute ladder.
- **Comparative & Regulatory Analysis (`docs/` & `pl/`):**  
  - **"Three Traffic Lights" Regulatory Boundary** (FINMA / GwG / AMLA own-account line vs. regulated financial intermediation, threshold-free `Art. 9 GwV` money/value transmission, `FINMA-RS 2011/1` Stand 4.11.2020, `TJPG` & revised `GwG` in force 1.10.2026, `FINMA-Aufsichtsmitteilung 06/2026`, and revised `GwV-FINMA` entering into force 1.01.2027);
  - **Dogmatic Foundation** (attribution, Business Judgment Rule, three *curae*, knowledge attribution, `Art. 754(2) / Art. 827 CO`, `Art. 5 lit. c UWG`);
  - **Entity Comparison** explaining why **GmbH** is the reference vehicle over *Verein* and *Stiftung*;
  - **Dispute Resolution & Arbitration Analysis** (`Swiss Rules 2021` `Art. 42` & `Appendix B` cost schedule, `Art. 243(1) ZPO` state courts up to `CHF 30,000`, and commentary on optional adjudication);
  - **Primary-Source Statutory Verification Table** (as of 22 December 2026) and **Two-Tier Bibliography**;
  - **Polish Comparative Chapter (`pl/`)** mapping the Swiss architecture against Polish Civil Code (KC), Commercial Companies Code (KSH / PSA), AML, and payment services rules.

### Deferred to `v1.0+` Roadmap
- Model statutes for **Swiss Verein** (non-commercial pilots) and **Swiss Stiftung** (ownerless / Zug foundation structures under `Art. 86a ZGB`).
- Full native-level German notarial pre-clearance and commercial register test filing.
- Verification of Level 2 secondary academic literature (monographs and journal articles explicitly flagged in `docs/06-bibliography.md`).

---

## Primary Audience: Consultation Call (Lawyers, Notaries & Zug Ecosystem)

This `v0.9-RFC` release is primarily written for **Swiss corporate lawyers, notaries, commercial register offices (especially Canton of Zug & Zurich), arbitration practitioners, and legal-tech researchers**. Comments via GitHub Issues or Pull Requests are particularly welcome on:
1. Commercial register acceptability of **Art. 6 `Musterstatuten`** (declarative attribution & machine-readable publication clause);
2. Scope of **`Art. 754(2) / Art. 827 CO`** and Business Judgment Rule protection through the `Systemreglement` and deterministic Transaction Commit Gate;
3. Evidentiary weight of the **hash-chained log (*Anscheinsbeweis* with hash receipts / external timestamping)** under `Art. 157 ZPO` and the calibrated dispute ladder (internal complaints `<= CHF 5,000` / state courts `<= CHF 30,000` / Swiss Rules expedited arbitration `> CHF 30,000`).

---

## Quickstart for Founders & Developers (1-Page Overview)

> **⚠️ Warning:** This Quickstart summarizes an unverified `v0.9-RFC` working draft for technical orientation only — do **not** deploy it in production without independent Swiss legal, regulatory, and notarial advice.

> *Build the technical controls around the legal wrapper — never rely on LLM prompts alone.*

1. **Choose your wrapper tier:**
   - Already have an operating company? Start with **Variant A** (`templates/variant-a/clauses-A1-A9-and-directive.en.md`).
   - Want ring-fenced liability and a dedicated agent entity? Incorporate a **Swiss GmbH** (**Variant B**: `Musterstatuten` + `Systemreglement` + `Geschäftsbedingungen`).
2. **Stay in the Green Zone (No FINMA/GwG licence):**
   - Trade strictly with **own assets, in own name, on own account**. Do **not** hold third-party funds, run escrow, custody third-party keys, or process third-party payments.
   - **Critical AMLA/GwG warning (`Art. 9 GwV` & VASP rules):** Money or value transmission for third parties (*Geld- oder Wertübertragungsgeschäft*) is professional **from the very first franc (zero threshold)** under `Art. 9 GwV`, and crypto/stablecoin intermediation or third-party wallet custody triggers strict VASP / AMLA supervision.
3. **Implement the 5 mandatory technical controls outside the LLM:**
   - **Deterministic Commit Gate (Structured Templates Only):** Hard-code permitted transaction types, per-tx / daily / monthly caps (with salami-slicing aggregation), and structured contract template schemas *outside* the prompt. Any free-text agreement, counterparty standard terms, or high-risk clause must bypass automatic execution and require a cryptographically signed human approval token.
   - **External Authority Registry:** Publish a machine-readable JSON file (e.g., `/.well-known/legal-context.json`) binding Agent ID, public key, limits, terms SHA-256 checksum, and live `status` (`ACTIVE / SUSPENDED / REVOKED`).
   - **Payee Whitelist & SECO Screening:** Block payments to any unlisted IBAN/wallet or any SECO sanctions match (`EmbG`); require out-of-band human verification for payee changes.
   - **Hash-Chained Audit Log, Hash Receipts & Knowledge Event SLA:** Log every tx + terms checksum for 10 years, issue signed hash receipts to counterparties (or anchor hashes via an independent timestamp provider), and auto-escalate legal notices/claims to humans within 24h (4h urgent).
   - **Kill-Switch & Full De-authorisation:** Flip live status to `SUSPENDED` on prompt injection / anomaly; on `REVOKED`, revoke signing keys, API keys, OAuth tokens, and payment rails simultaneously.

### Illustrative External Authority Registry (`/.well-known/legal-context.json`)

See also standalone schema example at [`schemas/legal-context.schema.example.json`](schemas/legal-context.schema.example.json).

```json
{
  "schema": "swiss-ai-agent-wrapper/v0.9-rfc",
  "entity": {
    "legalName": "Example Agent Ops GmbH",
    "uid": "CHE-000.000.000",
    "seat": "Zug, Switzerland",
    "serviceAddress": "Bahnhofstrasse 1, 6300 Zug, Switzerland"
  },
  "agent": {
    "agentId": "urn:agent:che-000000000:procurement-01",
    "status": "ACTIVE",
    "statusUpdatedAt": "2026-12-22T17:00:00Z",
    "publicKey": "ed25519:BASE64_PUBLIC_KEY",
    "subAgentsAllowed": false
  },
  "authority": {
    "permittedTypes": [
      "digital-services-subscription",
      "standard-b2b-procurement"
    ],
    "structuredTemplatesOnly": true,
    "caps": {
      "currency": "CHF",
      "perTransaction": 5000,
      "perDay": 20000,
      "perMonth": 100000
    },
    "humanReleaseTimeoutHours": 24,
    "commitGateEnforced": true,
    "highRiskClausesRequireHumanRelease": true
  },
  "terms": {
    "url": "https://example.ch/legal/agent-terms-v0.9.pdf",
    "sha256": "<SHA256_HEX_OF_PUBLISHED_TERMS_PDF>",
    "governingLaw": "CH (excl. conflict-of-laws rules & CISG)",
    "disputes": "Internal complaints <= CHF 5,000; state courts (Art. 243(1) ZPO) <= CHF 30,000; Swiss Rules expedited arbitration (Swiss Arbitration Centre, Zug) > CHF 30,000"
  }
}
```

---

## Repository Structure (`v0.9-RFC`)

```text
/
├── README.md                                          # Overview, RFC notice, Quickstart (EN)
├── LICENSE                                            # Dual-licensing notice + full CC BY 4.0 Legal Code
├── RELEASE_CHECKLIST_v0.9-RFC.md                      # Pre-release verification checklist (P0 & primary sources)
├── schemas/
│   └── legal-context.schema.example.json              # Standalone /.well-known/legal-context.json example
├── templates/
│   ├── variant-a/
│   │   └── clauses-A1-A9-and-directive.en.md          # Clauses A-1 to A-9 + Internal Directive + LCP mapping (EN)
│   └── variant-b-gmbh/
│       ├── 01-musterstatuten.de.md                    # Draft Swiss GmbH Articles of Association, Art. 1–9 (DE + EN notes)
│       ├── 02-systemreglement.de.md                   # Internal System Regulations, §§ 1–12 (DE + EN notes)
│       └── 03-geschaeftsbedingungen.de.md             # External Transaction Terms, Ziff. 1–10 (DE + EN overview)
├── docs/
│   ├── 01-introduction-and-three-lights.md            # Framework thesis & FINMA/GwG "Three Traffic Lights" (EN)
│   ├── 02-dogmatic-foundation.md                      # Attribution, BJR, three curae, knowledge attribution (EN)
│   ├── 03-entity-comparison-gmbh.md                   # Why GmbH over Verein & Stiftung (EN)
│   ├── 04-disputes-and-arbitration.md                 # Dispute ladder, Swiss Rules Appendix B, adjudication note (EN)
│   ├── 05-statutory-verification-table.md             # Primary-source verification table as of 2026-12-22 (EN/PL)
│   └── 06-bibliography.md                             # Two-tier bibliography (Level 1 verified vs. Level 2 v1.0)
└── pl/
    └── 01-analiza-porownawcza-polska.md               # Polish comparative chapter with verified ELI citations (PL)
```

---

## Bibliography Transparency & Verification Standard

All cited statutory provisions (Swiss CO/OR, ZGB, HRegV, GwG, GwV, TJPG, EmbG, IPRG, ZPO, UWG, Swiss Rules 2021; Polish KC, KSH, AML, UUP) were verified directly against official consolidated primary sources (**Fedlex**, **FINMA**, **Swiss Arbitration Centre**, **Sejm ELI/ISAP**) on **22 December 2026** (see [`docs/05-statutory-verification-table.md`](docs/05-statutory-verification-table.md)). Secondary academic literature is transparently split into **Level 1** (sources in hand) and **Level 2** (directional references scheduled for full page-level verification prior to `v1.0`; see [`docs/06-bibliography.md`](docs/06-bibliography.md)).

---

## License

This repository is dual-licensed:

- **Documentation, analysis and legal templates** (`docs/`, `templates/`, `pl/`, `README.md`): **Creative Commons Attribution 4.0 International (CC BY 4.0)** - full Legal Code in [`LICENSE`](LICENSE).
- **Machine-readable JSON schemas and examples** (`schemas/`): **CC0 1.0 Universal (Public Domain Dedication)** - full Legal Code in [`schemas/LICENSE-CC0`](schemas/LICENSE-CC0), so developers can deploy `/.well-known/legal-context.json` in production without attribution overhead.

## Disclaimer

This material is provided solely for informational, academic, and public-consultation purposes under the licenses stated above. Nothing in this repository constitutes legal, tax, or regulatory advice, nor does it create an attorney-client relationship. Always consult qualified Swiss counsel and a Swiss notary before incorporating a vehicle or deploying autonomous agents in commerce.
