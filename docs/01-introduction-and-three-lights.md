# 01 — Introduction & Regulatory Boundary (“Three Traffic Lights”)

> **Status:** `v0.9-RFC` | `WORKING DRAFT — NOT FOR PRODUCTION USE — NOT LEGAL ADVICE`  
> **Author:** Ewa Winarska-Rybska, attorney-at-law (adwokat, Poland) | **License:** CC BY 4.0  
> **Regulatory verification date:** 22 December 2026 (Fedlex, FINMA)

---

## 1. Introduction: The Missing Legal Layer Beneath Agentic Protocols

Autonomous AI agents already negotiate, place orders, and initiate payments. Yet under Swiss law — and virtually every other legal system — an AI agent has **no legal personality**. It cannot hold assets, enter into contracts in its own right, or be validly served with legal process.

Open technical protocols such as the **Legal Context Protocol (LCP)** solve *discoverability*: they publish machine-readable pointers to transaction terms, limits, and dispute venues. What no protocol can supply on its own is the **legal wrapper itself** — a registered legal entity, an asset substrate, a human accountability anchor resident in Switzerland, and an official address for service of process.

> **Core thesis:** *LCP makes the legal wrapper of a transaction discoverable; this Standard supplies the wrapper itself.*

This Standard requires **no statutory reform**. Existing Swiss law (*de lege lata*) already supplies every building block: the Swiss GmbH (`Art. 772 ff. OR`), natural-person management (`Art. 809 Abs. 2 OR`), a Swiss-resident signatory with ownership-register access (`Art. 814 Abs. 3 OR`), established attribution rules for automated declarations and auxiliaries (`Art. 101 OR`), and contractual freedom for B2B transaction terms.

**Scope of `v0.9-RFC`:**
- **Variant A (Enterprise Agent):** Nine model clauses (`Clauses A-1 to A-9`) + `Internal Directive` for operating companies deploying agents without a separate vehicle.
- **Variant B (GmbH Reference Vehicle):** Three-layer corporate and contractual stack (`Musterstatuten` + `Systemreglement` + `Geschäftsbedingungen`).
- **Deferred to `v1.0+`:** Model statutes for *Verein* (non-commercial pilots) and *Stiftung* (ownerless Zug foundation structures under `Art. 86a ZGB`).

---

## 2. The Regulatory Boundary — “Three Traffic Lights” (FINMA / GwG / AMLA)

A legal wrapper is only safe if its operators know where ordinary commercial activity ends and regulated financial intermediation begins.

### Green Light — Safe Operating Zone of the Standard (No FINMA / SRO Licence)
- Selling the vehicle's **own goods or services** and purchasing inputs **in its own name, on its own account, using its own assets** (`Musterstatuten` `Art. 2 Abs. 1`; `Systemreglement` `§ 9 Abs. 1`).
- Receiving payments exclusively as consideration for the vehicle's own performances, processed through licensed payment service providers (`§ 9 Abs. 3`).
- Publishing machine-readable authority limits, maintaining tamper-evident logs, running internal complaint handling, and resolving B2B disputes via state courts or Swiss Rules arbitration.

### Yellow Light — Thresholds & Regulatory Developments to Monitor
1. **Four Professional Financial Intermediation Thresholds (`Art. 7 Abs. 1 lit. a–d GwV`, [Fedlex SR 955.01](https://www.fedlex.admin.ch/eli/cc/2015/791/de), Stand 1.10.2026):**
   Where an activity substantively constitutes financial intermediation under `Art. 2 Abs. 3 GwG`, it becomes *professional* (*berufsmässig*) upon exceeding any of:
   - **(a)** gross revenue `> CHF 50,000` per calendar year;
   - **(b)** business relationships with `> 20` counterparties per calendar year (often the first threshold hit by high-frequency agents);
   - **(c)** power of disposal over third-party assets `> CHF 5,000,000` at any time; or
   - **(d)** transaction volume `> CHF 2,000,000` per calendar year.
   *Key distinction:* Pure own-account commercial sales do **not** trigger `Art. 7 GwV` regardless of volume — the thresholds apply only once the underlying activity is financial intermediation in third-party assets.
2. **FINMA Circular 2011/1 (*FINMA-RS 2011/1*, Stand 4 November 2020) & 2026–2027 AMLA Reforms:**
   - **In force since 1 October 2026:** The Federal Act on Transparency of Legal Entities (`TJPG`, `SR 955.3`) and the revised Anti-Money Laundering Act (`GwG`, introducing `Art. 2 Abs. 3bis–3ter` for advisors / *Beratertätigkeit*) entered into force on **1 October 2026**.
   - **FINMA Guidance 06/2026 ([FINMA-Aufsichtsmitteilung 06/2026](https://www.finma.ch/~/media/finma/dokumente/dokumentencenter/myfinma/4dokumentation/finma-aufsichtsmitteilungen/20261110-finma-aufsichtsmitteilung-06-2026.pdf?sc_lang=en), 10 November 2026):** FINMA confirmed that `FINMA-RS 2011/1` (Stand 4.11.2020) remains in force for financial intermediation (`Art. 2 Abs. 2 & 3 GwG`), does **not** apply to advisors, and that margin numbers **`Rz 3, 60, 96, and 110–141`** (including lawyers/notaries `Rz 114–123`) are no longer applied insofar as they conflict with the higher-ranking revised law. A formal revision of `FINMA-RS 2011/1` has been announced.
   - **Entering into force 1 January 2027:** The revised `GwV-FINMA` ([FINMA release of 10.11.2026](https://www.finma.ch/de/news/2026/11/20261110-mm-gwv-finma/)) takes effect on **1 January 2027**.
3. **Commercial & Legal Scaling Signals:** Growing transaction volumes warrant voluntarily raising share capital above `CHF 20,000` and retaining an auditor (note that under `Art. 727a Abs. 2 zd. 2 & Abs. 2bis OR`, in force since 1.01.2025, opting out of limited audit is strictly prospective and requires attaching prior-year financial statements). Consumer counterparties also trigger mandatory forum and consumer-protection rules that limit B2B dispute clauses.

### Red Light — Prohibited Without Licensing / Excluded from `v0.9-RFC` & `v1.0`
1. **Threshold-Free Money or Value Transmission (`Art. 9 GwV`, [Fedlex SR 955.01](https://www.fedlex.admin.ch/eli/cc/2015/791/de)):**
   Under `Art. 9 GwV`, **money or value transmission (*Geld- oder Wertübertragungsgeschäft*) is always professional from the very first franc (zero threshold)**, subject only to a narrow exception where conducted exclusively for closely related persons (*nahestehende Personen*) with gross revenue `<= CHF 50,000/year`.
2. **Third-Party Assets, Escrow (LCP Level 4), Payment Services, and Key Custody (`Art. 2 Abs. 3 GwG`):**
   Accepting, holding, or forwarding third-party funds or cryptoassets, acting as an escrow agent, providing payment services for third parties, or custodying third-party cryptographic keys triggers Swiss AMLA supervision (SRO affiliation or FINMA licence) and VASP compliance duties. All of these are explicitly prohibited by `Systemreglement` `§ 9 Abs. 2` and `Geschäftsbedingungen` `Ziff. 4.1`.
3. **Corporate & Civil-Law Hard Boundaries:**
   - An AI agent cannot be appointed as a corporate organ (`Art. 809 Abs. 2 OR`).
   - Transactions requiring qualified form (notarial deed), real estate, equity participations, credit/guarantees, and litigation acts are excluded from autonomous execution (`Systemreglement` `§ 3 Abs. 2`).
   - **No shield for bad faith:** Abusing the corporate wrapper triggers piercing the corporate veil (*Durchgriff*, `Art. 2 Abs. 2 ZGB`). The wrapper does not displace product-liability, sector-specific, sanctions (`EmbG`), or data-protection (`DSG` / `GDPR`) obligations.

---

## 3. IP Protection of Autonomous Agent Outputs (`Art. 5 lit. c UWG`)

Outputs generated autonomously by an AI system without human creative expression generally do not qualify for Swiss copyright protection (human-authorship requirement), and an AI system cannot be named as an inventor (Swiss Federal Administrative Court, `B-2532/2024`, 4 July 2025). Consequently, commercial protection of agent outputs rests on:
1. **Contractual allocation** in the transaction terms; and
2. **Unfair competition protection against parasitic misappropriation** of marketable work results under **`Art. 5 lit. c UWG`** ([Fedlex SR 241](https://www.fedlex.admin.ch/eli/cc/1988/223_223_223/de), Stand 1.07.2025: *«das marktreife Arbeitsergebnis eines andern ohne angemessenen eigenen Aufwand durch technische Reproduktionsverfahren als solches übernimmt und verwertet»*).
