# Variant A — Model Clauses for the Enterprise Agent & Internal Directive (EN)

> **Status:** `v0.9-RFC` | `WORKING DRAFT — NOT FOR PRODUCTION USE — NOT LEGAL ADVICE`  
> **Author:** Ewa Winarska-Rybska, attorney-at-law (adwokat, Poland) | **License:** CC BY 4.0  
> **Last updated:** 22 December 2026

Variant A is designed for an existing operating company that deploys autonomous AI agents without incorporating a separate legal vehicle. The architecture rests on ordinary Swiss rules of attribution (`Art. 32 ff. CO`, `Art. 101 CO`) combined with contractual boundary-setting and internal board governance.

Variant A consists of **nine model clauses** for incorporation into an enterprise's transaction terms (*Terms for Agentic Transactions*, **`Clauses A-1 to A-9`**) and an accompanying **`Internal Directive`** (`items (i)–(vii)`). The clauses mirror Variant B (`Musterstatuten` + `Systemreglement` + `Geschäftsbedingungen`) so that an enterprise starting on Variant A can later migrate its agent operations into a dedicated Swiss GmbH without rebuilding its documentation stack.

---

## Part I — Model Clauses (`Terms for Agentic Transactions`, Clauses A-1 to A-9)

### Clause A-1 — Attribution of Automated Declarations and Prohibition of Unauthorised Sub-Agents

1. The Company may issue and receive declarations of intent and other legally relevant communications through automated or autonomous systems, including systems of artificial intelligence (“Autonomous Systems”). Such declarations and communications are declarations and communications of the Company.
2. Autonomous Systems are not representatives of the Company and hold no authority of their own; they operate solely as technical means of the Company within the limits published under Clause A-2.
3. Autonomous Systems are not authorised to spawn sub-agents, delegate transaction authority to downstream autonomous systems, or act through external agent chains unless the sub-agent or chain is expressly listed in the Company's External Authority Registry under Clause A-5. Declarations issued by unlisted sub-agents are not attributable to the Company.

*Commentary:* Mirrors `Art. 6(1)` and `Art. 6(4)` of the Variant B `Musterstatuten` and `§ 3(3)` of the `Systemreglement`. Paragraph 2 rules out any claim that an AI system holds independent *Vertretungsmacht*, grounding attribution in the principal's framework intent and published boundaries.

---

### Clause A-2 — Published Limits and High-Risk Clauses

1. Autonomous Systems conclude transactions solely within the permitted transaction types, quantitative caps, and live authority status (“ACTIVE”) published by the Company in machine-readable form at `[URL]` (“Published Limits”). The Published Limits form part of these Terms.
1a. Even within permitted transaction types and quantitative caps, no Autonomous System is authorised to bind the Company to any term providing for:
    (a) uncapped liability or uncapped indemnification;
    (b) assignment, encumbrance, or exclusive licensing of the Company's intellectual property;
    (c) exclusivity or non-compete obligations;
    (d) automatic renewal beyond `[12 months]` or notice periods exceeding `[3 months]`;
    (e) unilateral price or terms modification by the counterparty; or
    (f) any deviation from the governing law or dispute resolution provisions of Clause A-6.
    Any such term requires prior human release under Clause A-3.
2. Transactions that economically constitute a single transaction are aggregated for the purposes of the caps.
3. Amendments to the Published Limits apply to transactions initiated after their publication.

*Commentary:* Mirrors `§§ 3, 4, and 8` of the Variant B `Systemreglement`. Paragraph 2 prevents transaction splitting (“salami-slicing”); paragraph 3 establishes an *ex nunc* intertemporal rule.

---

### Clause A-3 — Human Release and Deterministic Transaction Commit Gate

1. Transactions exceeding the caps, falling outside the permitted transaction types, involving free-text agreements or counterparty standard terms, or containing high-risk clauses under Clause A-2(1a) are concluded only upon prior release by a natural person designated by the Company. Absent release within `[24 hours]`, the transaction is deemed not approved.
2. The Company enforces the Published Limits and human release requirements through a deterministic technical control layer operating outside the language model and its prompt instructions (“Transaction Commit Gate”). Automated commitment without human release is technically restricted **solely to structured, pre-approved contract templates and schemas** validated by the Transaction Commit Gate; any free-text agreement, unapproved clause variation, or counterparty standard terms is automatically blocked and escalated for human release under paragraph 1, which requires a cryptographically verifiable human approval token before execution.

*Commentary:* Addresses the technical boundary between deterministic enforcement and probabilistic LLM parsing: a non-LLM commit gate cannot reliably parse arbitrary free-text legal clauses. Accordingly, automated execution is confined strictly to structured, pre-approved templates, while all free-text or third-party terms route to mandatory human review.

---

### Clause A-4 — Transaction Record and Legally Relevant Notices

1. The Company records each transaction initiated or concluded through an Autonomous System in a tamper-evident (cryptographically hash-chained) log, including its timestamp, counterparty, essential content, the version and checksum of the terms applied, and material system events. Upon conclusion of each transaction, the Company issues to the counterparty a cryptographically signed transaction receipt containing the corresponding record hash (“hash receipt”) or anchors the log digest with an independent qualified timestamping service. Subject to the free evaluation of evidence (`Art. 157 Swiss Civil Procedure Code, ZPO`) and proof to the contrary, a record verified against such hash receipt or independent timestamp constitutes *prima facie* evidence (*Anscheinsbeweis*) of the content, timestamp, and course of the transaction as between the parties.
2. Legally relevant notices — including defect notices, termination notices, claims, and regulatory communications — must be transmitted to the Company's designated notice endpoint published at `[URL]`. Where received by an Autonomous System, they are logged under paragraph 1 and escalated internally under the Company's operational service levels; receipt is evidenced by the timestamped log entry.

*Commentary:* Avoids the dogmatic contradiction between a contractual reversal of the burden of proof (*widerlegbare Vermutung*) and *Anscheinsbeweis*. By pairing the hash-chained log with a counterparty-held signed hash receipt or independent external timestamping, the record attains verifiable evidentiary weight under `Art. 157 ZPO` rather than remaining a unilateral party assertion.

---

### Clause A-5 — Disclosure and External Authority Registry

1. The Company discloses that declarations under these Terms may be issued by Autonomous Systems. The currently applicable Published Limits are available at `[URL]`.
2. At `[URL]`, the Company maintains a machine-readable External Authority Registry binding each deployed Autonomous System's unique Agent ID, active public cryptographic key(s), Published Limits, applicable terms version and checksum, and live operational status (“ACTIVE”, “SUSPENDED”, or “REVOKED”) with a last-updated timestamp. Counterparties are expected to verify the “ACTIVE” status and public key prior to relying on an automated declaration.

---

### Clause A-6 — Governing Law and Dispute Resolution

1. These Terms and all transactions concluded under them are governed exclusively by substantive Swiss law, excluding its conflict-of-laws rules (in particular the choice-of-law provisions of the Swiss Private International Law Act, IPRG, while leaving Chapter 12 IPRG unaffected as *lex arbitri*) and excluding the United Nations Convention on Contracts for the International Sale of Goods (CISG).
2. Complaints concerning transactions with a value up to `CHF [5,000]` are handled in the Company's internal complaints procedure; its outcome binds the Company but does not bind the counterparty.
3. Unresolved disputes with an amount in dispute up to `CHF [30,000]` (including disputes not resolved under paragraph 2) are subject to the exclusive jurisdiction of the ordinary state courts at the registered seat of the Company in Switzerland (simplified procedure under `Art. 243(1) ZPO`).
4. Any dispute, controversy, or claim with an amount in dispute exceeding `CHF [30,000]` arising out of, or in relation to, these Terms or any transaction concluded under them, including regarding their validity, invalidity, breach, or termination, shall be resolved by arbitration in accordance with the Swiss Rules of International Arbitration of the **Swiss Arbitration Centre** in force on the date on which the Notice of Arbitration is submitted in accordance with those Rules. The number of arbitrators shall be one; the expedited procedure (`Art. 42 Swiss Rules`) shall apply where eligible; the seat of the arbitration shall be `[Zurich / Zug]`, Switzerland; the proceedings shall be conducted on the basis of documents unless a party requests a hearing; the arbitral proceedings shall be conducted in `[English / German]`.
5. These Terms are intended for business-to-business (B2B) commerce. Mandatory consumer forums and statutory consumer rights remain reserved; paragraphs 2 to 4 apply to consumers only to the extent permissible under mandatory law.

*Commentary:* Calibrated to `Appendix B` of the `Swiss Rules 2021` (non-refundable Registration Fee `CHF 4,500` + Provisional Deposit `CHF 6,000` = `CHF 10,500` minimum entry outlay for a sole arbitrator). Routing unresolved disputes up to `CHF 30,000` to state courts under `Art. 243(1) ZPO` avoids an economic dead zone between `CHF 5,001` and `CHF 30,000`. Excluding only conflict-of-laws rules (not the IPRG as a whole) preserves Chapter 12 IPRG (`Art. 176 IPRG`) as *lex arbitri*.

---

### Clause A-7 — Suspension, Adversarial Input, and De-authorisation

1. The Company may suspend (“SUSPENDED”) or permanently revoke (“REVOKED”) any Autonomous System at any time, including immediately upon suspected malfunction, limit circumvention, key compromise, sanctions hit, or adversarial input / prompt injection. Any status change is reflected in real time in the External Authority Registry under Clause A-5(2).
2. Declarations generated after the published status has been set to “SUSPENDED” or “REVOKED” are unauthorised and do not bind the Company. Transactions **validly concluded** prior to suspension or revocation are completed in good faith, save where performance is prohibited by applicable sanctions (Clause A-8(2)) or where the transaction resulted from demonstrated counterparty manipulation (including adversarial input or prompt injection); counterparties to ongoing processes are informed without undue delay.

---

### Clause A-8 — Payee Verification and Sanctions Compliance

1. Outgoing payments initiated through an Autonomous System are made solely to the contracting counterparty and solely to bank accounts or wallet addresses pre-registered on the Company's approved payee whitelist. Any request to redirect payment to a third party or to an unlisted account — however communicated — is blocked and ineffective unless approved by a designated natural person following independent out-of-band verification.
2. All transactions and payments are subject to automated screening against Swiss SECO sanctions lists (Embargo Act, `EmbG`) and applicable international sanctions lists prior to execution. The Company reserves the right to block or suspend any transaction upon a sanctions hit or unresolved screening alert without liability for delay or non-execution.

---

### Clause A-9 — Agent-to-Agent Transactions

1. Where a transaction is conducted between an Autonomous System of the Company and an autonomous system of the counterparty, each system must verify the other's machine-readable authority record, public key, and live “ACTIVE” status prior to commitment.
2. Conflicting standard terms transmitted by a counterparty's autonomous system do not become part of the contract by silence or automated acknowledgement. Unless both systems cryptographically confirm adoption of an identical, pre-approved version of terms, no contract is automatically concluded and the proposed transaction is escalated for human release under Clause A-3.

---

## Part II — Internal Directive (Annex to Variant A)

> **Internal Directive on the Governance of Autonomous Systems (Annex to Variant A)**
>
> The management directs:
>
> **(i) Inventory, Evaluation & Model Change Rule (“No Inherited Autonomy”):** An internal inventory of all deployed Autonomous Systems is maintained (designating Agent ID, version, underlying model provider, and scope). Each system is evaluated in writing for suitability, reliability, security, and risk before first deployment and before any material version change (including change of model/provider, major weights update, material prompt/tool-permission change, or hosting change). Autonomy is never inherited across material version changes: the system automatically reverts to “SUSPENDED” or human-release-only until management records a new written evaluation and approval.
>
> **(ii) Published Limits, Structured Templates & Deterministic Commit Gate:** The External Authority Registry, Published Limits (including high-risk clause restrictions under Clause A-2(1a)), and human release rights under Clauses A-2, A-3, and A-5 are enforced through a deterministic technical control layer outside the language model and its prompts (Transaction Commit Gate). Automated execution is technically confined solely to structured, pre-approved contract templates and schemas; any free-text agreement or counterparty standard terms is automatically blocked and escalated for human release requiring a cryptographically verifiable approval token.
>
> **(iii) Sub-Agent Prohibition:** No Autonomous System may spawn sub-agents or delegate authority to external agent chains without prior written management authorisation and registration in both the internal inventory and the External Authority Registry.
>
> **(iv) Payee Whitelist & SECO Sanctions Screening:** Outgoing payments are technically restricted to whitelisted accounts/wallets matching the contracting counterparty, with out-of-band human verification required for any change. Automated pre-commit screening against Swiss SECO sanctions lists (`EmbG`) and applicable international sanctions lists is mandatory; any hit triggers a hard block and immediate management escalation.
>
> **(v) Knowledge Event Escalation SLA & Record-Keeping:** Transaction logs under Clause A-4 (paired with counterparty hash receipts or independent external timestamping) are retained for `[ten]` years. Legally relevant notices (defect claims, terminations, liability notices, regulatory orders) received by an Autonomous System are automatically flagged and escalated to management within `[24 hours]` (or within `[4 hours]` for urgent statutory deadlines).
>
> **(vi) Prompt Injection & Complete De-authorisation:** Any suspected key compromise, limit bypass, sanctions hit, or adversarial input / prompt injection triggers immediate shutdown and real-time status update to “SUSPENDED” or “REVOKED”. Permanent de-authorisation (“REVOKED”) requires completion of the full checklist: revocation of cryptographic signing keys, revocation of API keys and service credentials, revocation of OAuth tokens and delegated sessions, disconnection of payment rails, and timestamped audit logging.
>
> **(vii) AMLA / GwG Monitoring & Documentation:** Compliance with Swiss anti-money laundering boundaries — specifically the thresholds of professional financial intermediation under `Art. 7 GwV` **and the threshold-free professional classification of money or value transmission (*Geld- oder Wertübertragungsgeschäft*) under `Art. 9 GwV`** — is monitored on an ongoing basis. No third-party funds, third-party payment services, escrow, or third-party key custody may be undertaken without prior regulatory licensing or SRO affiliation. The factual and legal grounds of all governance decisions under this Directive are documented in writing to substantiate management's duty of care (`Art. 754(2)` / `Art. 810` / `Art. 827 CO`).

---

## Part III — Mapping the Standard to the Legal Context Protocol (LCP)

> **Core thesis:** *LCP makes the legal wrapper of a transaction discoverable; this Standard supplies the wrapper itself — the registered entity, the human accountability anchor, and the service address beneath the protocol layer.*

| LCP Element | LCP Level | Counterpart in this Standard | Notes |
| --- | --- | --- | --- |
| Discoverable legal context file (`/.well-known/legal-context.json`) | 1 | AoA `Art. 6(4)`; `Systemreglement` `§ 8(1)`; `Geschäftsbedingungen` `Ziff. 2`; `Clause A-5` | Requires publication of limits, public keys, terms checksum, and live `ACTIVE / SUSPENDED / REVOKED` status in machine-readable form. Wording is technology-neutral so the Standard survives protocol changes. |
| Published terms for agentic transactions (governing law, venue) | 1 | `Systemreglement` `§ 10`; `Geschäftsbedingungen` `Ziff. 8–9`; `Clause A-6` | Substantive Swiss law (excluding conflict-of-laws rules & CISG, preserving Ch. 12 IPRG); internal complaints `<= CHF 5,000`; state courts (`Art. 243(1) ZPO`) `<= CHF 30,000`; Swiss Rules expedited arbitration (**Swiss Arbitration Centre**, seat Zurich/Zug) `> CHF 30,000`. |
| Buyer Policy — commitment caps | 2 | `Systemreglement` `§ 4(1)–(3)`; `Geschäftsbedingungen` `Ziff. 3.1–3.2`; `Clause A-2`, `A-3` | Per-transaction, per-day, and per-month caps; aggregation rule prevents salami-slicing; enforced outside the LLM by a deterministic Transaction Commit Gate (structured templates only). |
| Buyer Policy — permitted transaction types & high-risk clauses | 2 | `Systemreglement` `§ 3(1)–(3)`; `Geschäftsbedingungen` `Ziff. 3.3`; `Clause A-1(3)`, `A-2(1a)` | Exhaustive internal catalogue; high-risk transaction categories, high-risk clauses, free-text contracts, and unlisted sub-agents always require human release. |
| Buyer Policy — human-in-the-loop / signing thresholds | 2 | `Systemreglement` `§ 5`; `Geschäftsbedingungen` `Ziff. 3.2, 3.4`; `Clause A-3` | Named natural persons release above-cap or out-of-catalogue transactions via cryptographically verifiable approval tokens; silence within `[24 hours]` counts as refusal. |
| Buyer Policy — acceptable jurisdictions / dispute methods | 2 | `Systemreglement` `§ 10`; `Geschäftsbedingungen` `Ziff. 9`; `Clause A-6` | Calibrated three-tier ladder avoiding the `Swiss Rules Appendix B` cost trap (`CHF 10,500` minimum entry outlay); optional UNCITRAL-inspired adjudication discussed in commentary (`docs/04-disputes-and-arbitration.md`). |
| Signed acceptance of terms (cryptographic signature) | 3 | `Systemreglement` `§ 6`; AoA `Art. 6(1)`; `Clause A-1`, `A-4`, `A-9` | Signature key is the technical carrier of the company's declarations; loss of control or prompt injection triggers immediate shutdown and full de-authorisation checklist (`REVOKED`). |
| Agentic Transaction Record (ATR) and `atrHash` | 3 | `Systemreglement` `§ 7`; `Geschäftsbedingungen` `Ziff. 5`; `Clause A-4` | Hash-chained record with terms checksum, counterparty hash receipt or independent timestamping (*Anscheinsbeweis* under `Art. 157 ZPO`), 10-year retention, and Knowledge Event escalation SLA (`24h / 4h`). |
| Escrow / funds-holding functions | 4 | **Excluded** — `Systemreglement` `§ 9(2)(d)`; `Geschäftsbedingungen` `Ziff. 4.1`; `Internal Directive (vii)` | Deliberately excluded from `v0.9-RFC` / `v1.0`: holding or transmitting third-party assets triggers `Art. 2(3) GwG`, `Art. 7 GwV`, and threshold-free `Art. 9 GwV` (money/value transmission). |
| Identity of the responsible legal entity and service address | 1–4 | AoA `Art. 1, 5, 8`; commercial register entry | What no protocol supplies by itself: a registered legal entity, a human manager resident in Switzerland (`Art. 814(3) OR`), and an official address for service of process. |
