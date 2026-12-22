# 03 — Entity Comparison: Why Swiss GmbH Over Verein & Stiftung

> **Status:** `v0.9-RFC` | `WORKING DRAFT — NOT FOR PRODUCTION USE — NOT LEGAL ADVICE`  
> **Author:** Ewa Winarska-Rybska, attorney-at-law (adwokat, Poland) | **License:** CC BY 4.0  
> **Statutory verification date:** 22 December 2026 (Fedlex `SR 220 OR`, `SR 210 ZGB`, `SR 221.411 HRegV`)

---

## 1. Evaluation Criteria for an Agent Wrapper

An operational legal wrapper for an autonomous AI agent must deliver six functions:
1. **Clear attribution** (human organ governing the AI tool);
2. **Public register transparency** (verifiable entity identity, seat, and purpose);
3. **Liability substrate** (dedicated capital and valid service address);
4. **Unrestricted commercial purpose** (transactional AI agents conclude paid contracts);
5. **Fast governance iteration** (updating technical limits without repeated notarial deeds); and
6. **International credibility** (recognisable to B2B counterparties and regulators).

---

## 2. Comparative Matrix

| Criterion | **Swiss GmbH** (`Art. 772 ff. OR`) — **Reference Vehicle (`v0.9-RFC`)** | **Swiss Verein** (`Art. 60–79b ZGB`) — *Deferred to `v1.0+`* | **Swiss Stiftung** (`Art. 80–89a ZGB`) — *Deferred to `v1.0+`* |
| --- | --- | --- | --- |
| **Commercial purpose** | Unrestricted commercial purpose (`Art. 2` AoA) | Restricted: must have a **non-economic primary purpose**; commercial operations only auxiliary | Permitted in Zug ecosystem practice, but subject to strict purpose-lock & supervisory oversight |
| **Capital / Liability substrate** | `CHF 20,000` minimum, fully paid in (`Art. 773 OR`; foreign currency `GBP/EUR/USD/JPY` possible per `Anhang 3 HRegV`) | `CHF 0` minimum (weak commercial trust substrate) | Typically `CHF 50,000+` initial endowment (practice) |
| **Human accountability anchor** | Managing directors must be natural persons (`Art. 809 Abs. 2 OR`); Swiss-resident signatory with quota/UBO register access (`Art. 814 Abs. 3 OR`) | Swiss-resident signatory required for registered associations (`Art. 69 Abs. 2 ZGB`); members register (`Art. 61a ZGB`) for associations subject to registration under `Art. 61 Abs. 2 Ziff. 3 ZGB` | Foundation board + federal/cantonal supervisory authority oversight |
| **Registration & AML transparency** | Mandatory commercial register entry | Exempt unless commercial (`Art. 61 Abs. 2 Ziff. 1`), audit-liable (`Ziff. 2`), or cross-border asset collection/distribution for charitable/social purposes (`Art. 61 Abs. 2 Ziff. 3`, `Abs. 2bis–2ter ZGB`, `Art. 120 HRegV`) | Mandatory notarial deed & commercial register entry |
| **Governance iteration speed** | **High:** two-tier split (notarial `Musterstatuten` + board-level `Systemreglement` amendable without notary) | High (general assembly), but exposed to purpose-challenge risk | **Low:** purpose/charter changes heavily restricted (requires `Art. 86a ZGB` reservation & supervisory approval) |
| **Best use case** | **Default commercial agent wrapper** (startups, enterprises, B2B agent operations) | Non-commercial research / open-source pilots | Ownerless protocol / ecosystem treasuries (Zug foundation model) |

*(Note: The Swiss AG / `Art. 620 ff. OR` behaves structurally like the GmbH and serves as a natural scaling vehicle, but its `CHF 100,000` minimum share capital makes it unnecessarily heavy as the baseline reference template.)*

---

## 3. Why GmbH Wins as the `v0.9-RFC` Reference Vehicle

1. **Statutory natural-person governance (`Art. 809 Abs. 2 OR`) & Swiss residency (`Art. 814 Abs. 3 OR`):** What is often misperceived as corporate friction is the exact feature counterparties and regulators demand — a physically reachable human director in Switzerland with statutory access to the ownership and beneficial-owner registers.
2. **Clean commercial purpose:** Unlike the *Verein* — where a revenue-generating transactional AI agent risks challenging the non-economic purpose boundary and triggering registration/member-list obligations (`Art. 61 Abs. 2 Ziff. 3`, `Art. 61a ZGB`, `Art. 120 HRegV`) — the GmbH is built for commercial contracting from day one.
3. **Two-tier iteration velocity:** Anchoring permanent attribution and oversight principles in notarial Articles (`Musterstatuten`, Art. 6) while placing dynamic technical parameters in a board-level `Systemreglement` lets operators iterate at software speed without notarial bottlenecks.

Model statutes for **Verein** (non-commercial pilots) and **Stiftung** (ownerless Zug structures with `Art. 86a ZGB` purpose-change reservation) remain on the **`v1.0+` roadmap**.
