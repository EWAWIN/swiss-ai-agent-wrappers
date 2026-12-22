# Geschäftsbedingungen für Geschäfte mit autonomen Systemen (Variant B — External Transaction Terms, DE)

> **Status:** `v0.9-RFC` | `WORKING DRAFT — NOT FOR PRODUCTION USE — NOT LEGAL ADVICE`  
> **Author:** Ewa Winarska-Rybska, attorney-at-law (adwokat, Poland) | **License:** CC BY 4.0  
> **Language:** English overview + normative clauses in Swiss legal German (Swiss `ss` orthography).  
> **Fassung:** `[Version 1.0, Datum]` | **Prüfsumme (SHA-256):** `<SHA256_HEX_OF_PUBLISHED_TERMS_PDF>`

---

## English Overview

In **Variant B (GmbH Vehicle)**, the legal architecture operates on three distinct layers:
1. **Notarial Articles of Association (`01-musterstatuten.de.md`, Art. 1–9):** permanent corporate anchor (attribution under `Art. 6(1)`, non-organ boundary under `Art. 6(4)`, unassignable three *curae* under `Art. 6(3)`, Swiss-resident representative under `Art. 5(2)`).
2. **Internal System Regulations (`02-systemreglement.de.md`, §§ 1–12):** board resolution binding the vehicle and its management internally, amendable without a notary.
3. **External Terms for Transactions with Autonomous Systems (`Geschäftsbedingungen`, Clauses 1–10 below):** the counterparty-facing contractual layer published in human- and machine-readable form pursuant to `Art. 6(4)` AoA and `§ 8` `Systemreglement`.

These `Geschäftsbedingungen` bind the **counterparty** to rules that cannot take effect externally through an internal board regulation alone: the real-time `ACTIVE / SUSPENDED / REVOKED` verification duty, the structured-template-only deterministic Transaction Commit Gate, the *Anscheinsbeweis* evidentiary framework backed by signed hash receipts or independent timestamping (`Art. 157 ZPO`), the Agent-to-Agent anti-battle-of-the-forms rule, the exclusion of conflict-of-laws rules and CISG (while preserving Chapter 12 IPRG), and the calibrated three-tier dispute resolution ladder.

> **Incorporation Note:** To satisfy Swiss incorporation standards for standard terms (and written/textual form requirements for arbitration clauses under `Art. 178 Abs. 1 IPRG` and `Art. 358 Abs. 1 ZPO`), the Company should ensure that counterparties confirm receipt and acceptance of the full text (or verifiable hash-bound version) of these `Geschäftsbedingungen` in text form at onboarding or prior to the first automated transaction, rather than relying solely on a passive JSON URL reference.

---

## Geschäftsbedingungen für Geschäfte mit autonomen Systemen der [Firma] GmbH

### 1. Geltungsbereich, Offenlegung und Rechtsstellung autonomer Systeme

1.1 Diese Geschäftsbedingungen regeln sämtliche Rechtsgeschäfte und rechtserheblichen Mitteilungen, die zwischen der [Firma] GmbH mit Sitz in [Gemeinde], Schweiz (nachfolgend «Gesellschaft») und ihren Vertragspartnern (nachfolgend «Gegenpartei») unter Einsatz automatisierter oder autonomer Systeme, einschliesslich Systemen der künstlichen Intelligenz (nachfolgend «autonome Systeme»), angebahnt, geschlossen oder abgewickelt werden.

1.2 Die Gesellschaft legt offen, dass Erklärungen im Rahmen dieser Geschäftsbedingungen durch autonome Systeme abgegeben und entgegengenommen werden. Gemäss Art. 6 der Statuten gelten solche Erklärungen als Erklärungen der Gesellschaft, soweit sie innerhalb der gemäss Ziffer 2 veröffentlichten Grenzen und bei aktivem Betriebsstatus abgegeben werden.

1.3 Autonome Systeme sind keine Organe der Gesellschaft und verfügen über keine eigene Vertretungsmacht; sie wirken ausschliesslich als technische Mittel der Gesellschaft. Sie sind nicht befugt, eigenständig Unteragenten (Sub-Agents) einzusetzen oder Befugnisse an externe Agentenketten zu delegieren, sofern das jeweilige System nicht ausdrücklich im Verzeichnis gemäss Ziffer 2 aufgeführt ist.

---

### 2. Veröffentlichtes Autorisierungsverzeichnis, Grenzen und Betriebsstatus

2.1 Die Gesellschaft veröffentlicht unter [URL] in menschen- und maschinenlesbarer Form ihr jeweils aktuelles Autorisierungsverzeichnis. Dieses enthält für jedes eingesetzte autonome System:
a) die eindeutige Systemkennung (Agent ID) sowie den oder die aktiven öffentlichen kryptografischen Schlüssel;
b) den abschliessenden Katalog der zulässigen Geschäftsarten und die betragsmässigen Limiten (je Einzelgeschäft, Kalendertag und Kalendermonat);
c) die jeweils anwendbare Fassung und Prüfsumme dieser Geschäftsbedingungen;
d) den in Echtzeit geführten Betriebsstatus («ACTIVE», «SUSPENDED» oder «REVOKED») samt Zeitstempel der letzten Aktualisierung.

2.2 Das Autorisierungsverzeichnis und die darin veröffentlichten Grenzen sind integrierender Bestandteil dieser Geschäftsbedingungen. Die Gegenpartei ist gehalten, vor dem Vertrauen auf eine automatisierte Erklärung den Status «ACTIVE», den öffentlichen Schlüssel und die massgeblichen Limiten abzurufen.

2.3 Änderungen des Autorisierungsverzeichnisses oder dieser Geschäftsbedingungen wirken für Geschäfte, die nach deren Veröffentlichung angebahnt werden. Erklärungen eines autonomen Systems, die nach Umstellung seines veröffentlichten Status auf «SUSPENDED» oder «REVOKED» erzeugt werden, sind nicht autorisiert und begründen keine Bindung der Gesellschaft.

---

### 3. Vertragsabschluss, strukturierte Vorlagen, Hochrisikoklauseln und Freigabevorbehalt

3.1 Teilgeschäfte, die wirtschaftlich ein einheitliches Geschäft bilden, werden für die Berechnung der veröffentlichten Limiten zusammengerechnet.

3.2 Ein automatisierter Vertragsabschluss ohne vorgängige menschliche Freigabe erfolgt durch die deterministische technische Kontrollschicht der Gesellschaft (Transaction Commit Gate) ausschliesslich auf Grundlage strukturierter, von der Gesellschaft vorgängig genehmigter Vertragsvorlagen und Schemata innerhalb des veröffentlichten Geschäftskatalogs und der veröffentlichten Limiten. Geschäfte, welche die veröffentlichten Limiten überschreiten, ausserhalb des zulässigen Geschäftskatalogs liegen, im Freitext formuliert sind oder fremde Allgemeine Geschäftsbedingungen der Gegenpartei einbeziehen, kommen erst zustande, wenn eine von der Geschäftsführung der Gesellschaft bezeichnete natürliche Person das Geschäft vorgängig freigibt und die Freigabe durch das Transaction Commit Gate mittels kryptografisch überprüfbarem Freigabe-Token bestätigt wird.

3.3 Derselbe Freigabevorbehalt gemäss Ziffer 3.2 gilt selbst innerhalb zulässiger Geschäftsarten und Limiten für jede Vertragsbestimmung, die vorsieht:
a) eine unbegrenzte Haftung oder Freistellung der Gesellschaft;
b) die Übertragung, Verpfändung oder ausschliessliche Lizenzierung von Immaterialgüterrechten der Gesellschaft;
c) Exklusivitäts- oder Konkurrenzverbotsabreden;
d) eine automatische Vertragsverlängerung über [12 Monate] hinaus oder Kündigungsfristen von mehr als [3 Monaten];
e) einseitige Preis- oder Bedingungsänderungsrechte der Gegenpartei; oder
f) eine Abweichung von Ziffer 8 (Anwendbares Recht) oder Ziffer 9 (Streiterledigung).

3.4 Erfolgt die Freigabe nicht innert [24 Stunden] nach Übermittlung des Antrags, gilt das Geschäft als nicht genehmigt.

---

### 4. Zahlungsverkehr, Zahlungsempfänger-Prüfung und Sanktionskonformität

4.1 Die Gesellschaft handelt ausschliesslich im eigenen Namen, auf eigene Rechnung und über eigene Vermögenswerte. Sie nimmt keine fremden Vermögenswerte zur Aufbewahrung, Weiterleitung oder treuhänderischen Verwaltung (Escrow) entgegen und erbringt keine Zahlungsdienste oder Geld- oder Wertübertragungsgeschäfte für Dritte.

4.2 Ausgehende Zahlungen der Gesellschaft erfolgen ausschliesslich an die vertragliche Gegenpartei und ausschliesslich auf vorgängig verifizierte und in der Positivliste der Gesellschaft erfasste Bankkonten oder Wallet-Adressen. Mitteilungen über eine Änderung der Zahlungsverbindung oder Umleitung einer Zahlung an Dritte sind ohne vorgängige unabhängige Verifizierung ausserhalb des laufenden Kommunikationskanals (Out-of-Band) und ausdrückliche Freigabe einer natürlichen Person unwirksam.

4.3 Sämtliche Geschäfte und Zahlungen unterliegen einer vorgängigen Prüfung gegen die geltenden Sanktionslisten des Staatssekretariats für Wirtschaft (SECO, EmbG) sowie anwendbare internationale Sanktionslisten. Bei einem Sanktionstreffer oder einer unklaren Prüflage ist die Gesellschaft berechtigt, den Abschluss oder die Zahlung ohne Haftung für Verzögerung oder Nichtausführung unverzüglich zu blockieren oder auszusetzen.

---

### 5. Aufzeichnung, Beweiswirkung und rechtserhebliche Mitteilungen

5.1 Die Gesellschaft zeichnet jedes durch ein autonomes System angebahnte oder geschlossene Geschäft manipulationssicher (kryptografisch verkettet) auf. Die Aufzeichnung umfasst Zeitpunkt, Gegenpartei, wesentlichen Geschäftsinhalt, angewendete Fassung und Prüfsumme dieser Geschäftsbedingungen sowie die massgeblichen Systemereignisse und wird während zehn Jahren aufbewahrt. Bei Geschäftsabschluss stellt die Gesellschaft der Gegenpartei eine kryptografisch signierte Quittung mit dem zugehörigen Prüfsummen-Nachweis (Hash-Quittung) zur Verfügung oder verankert den Prüfsummen-Digest bei einem unabhängigen qualifizierten Zeitstempeldienst.

5.2 Vorbehältlich der freien richterlichen Beweiswürdigung (Art. 157 ZPO) und des Gegenbeweises begründet eine gemäss Ziffer 5.1 geführte Aufzeichnung, die mit der der Gegenpartei ausgestellten Hash-Quittung oder einer unabhängigen Zeitstempel-Verankerung übereinstimmt, zwischen den Parteien einen Anscheinsbeweis für den Inhalt, den Zeitpunkt und den Ablauf des Geschäfts. Die Gesellschaft stellt der Gegenpartei auf begründetes Verlangen einen überprüfbaren Auszug des sie betreffenden Vorgangs zur Verfügung.

5.3 Rechtserhebliche Mitteilungen der Gegenpartei (namentlich Mängelrügen, Kündigungen, Mahnungen und Haftungsansprüche) sind an die unter [URL] bezeichnete elektronische Zustelladresse oder an die im Handelsregister eingetragene Sitzadresse der Gesellschaft zu richten.

---

### 6. Geschäfte zwischen autonomen Systemen (Agent-to-Agent)

6.1 Bei Geschäften zwischen einem autonomen System der Gesellschaft und einem autonomen System der Gegenpartei prüfen beide Systeme vor verbindlichem Abschluss gegenseitig Identität, öffentlichen Schlüssel, Befugnisgrenzen und den aktiven Betriebsstatus («ACTIVE»).

6.2 Allgemeine Geschäftsbedingungen der Gegenpartei, die diesen Geschäftsbedingungen widersprechen oder darüber hinausgehen, werden weder durch Schweigen noch durch automatisierte Empfangsbestätigungen Vertragsbestandteil. Stimmen die maschinenlesbaren Bedingungen beider Systeme nicht überein und bestätigen nicht beide Systeme kryptografisch dieselbe genehmigte Bedingungsfassung, kommt kein automatischer Vertrag zustande; der Vorgang wird zur menschlichen Freigabe gemäss Ziffer 3.2 eskaliert.

---

### 7. Stilllegung und Sicherheitsvorfälle

7.1 Die Gesellschaft ist berechtigt, jedes autonome System jederzeit unverzüglich stillzulegen («SUSPENDED» oder «REVOKED»), namentlich bei Fehlfunktionen, Umgehung von Limiten, Kompromittierung von Schlüsseln, Sanktionshinweisen oder gezielten Manipulationsversuchen (insbesondere Prompt-Injection).

7.2 Vor dem Zeitpunkt der Statusumstellung **rechtswirksam abgeschlossene** Geschäfte werden nach Treu und Glauben abgewickelt, sofern der Abwicklung weder ein Sanktionshindernis gemäss Ziffer 4.3 noch eine nachgewiesene Manipulation durch die Gegenpartei (insbesondere Prompt-Injection) entgegensteht; betroffene Gegenparteien werden unverzüglich informiert.

---

### 8. Anwendbares Recht

8.1 Diese Geschäftsbedingungen sowie sämtliche unter ihnen geschlossenen Geschäfte und daraus entstehenden Streitigkeiten unterstehen ausschliesslich materiellem schweizerischem Recht unter Ausschluss des Kollisionsrechts (insbesondere der Verweisungsnormen des IPRG) sowie des Übereinkommens der Vereinten Nationen über Verträge über den internationalen Warenkauf (CISG).

---

### 9. Streiterledigung

9.1 Für Streitigkeiten aus oder im Zusammenhang mit einem Geschäft bis zu einem Streitwert von CHF [5 000] führt die Gesellschaft ein internes Beschwerdeverfahren durch. Der Entscheid der Gesellschaft im Beschwerdeverfahren bindet die Gesellschaft, nicht jedoch die Gegenpartei.

9.2 Für sämtliche nicht erledigten Streitigkeiten mit einem Streitwert bis CHF [30 000] (einschliesslich Streitigkeiten, die im Verfahren gemäss Ziffer 9.1 nicht beigelegt wurden) sind ausschliesslich die ordentlichen staatlichen Gerichte am Sitz der Gesellschaft in der Schweiz zuständig (vereinfachtes Verfahren gemäss Art. 243 Abs. 1 ZPO).

9.3 Alle Streitigkeiten, Meinungsverschiedenheiten oder Ansprüche mit einem Streitwert über CHF [30 000] aus oder im Zusammenhang mit diesen Geschäftsbedingungen oder darunter geschlossenen Geschäften, einschliesslich deren Gültigkeit, Ungültigkeit, Verletzung oder Auflösung, werden durch ein Schiedsverfahren gemäss der Internationalen Schweizerischen Schiedsordnung des **Swiss Arbitration Centre** in der am Tag der Einreichung der Einleitungsanzeige geltenden Fassung endgültig entschieden. Das Schiedsgericht besteht aus einem Einzelschiedsrichter; es gilt das beschleunigte Verfahren (Art. 42 Swiss Rules), soweit anwendbar; Sitz des Schiedsgerichts ist [Zürich / Zug], Schweiz; das Verfahren wird auf Basis der Akten durchgeführt, sofern keine Partei eine mündliche Verhandlung verlangt; die Verfahrenssprache ist [Englisch / Deutsch].

9.4 Diese Geschäftsbedingungen richten sich an den Geschäftsverkehr zwischen Unternehmen (B2B). Gegenüber Konsumentinnen und Konsumenten bleiben zwingende gesetzliche Gerichtsstände und Schutzvorschriften vorbehalten; die Ziffern 9.1 bis 9.3 gelten ihnen gegenüber nur insoweit, als sie gesetzlich zulässig sind.

*Commentary on Ziff. 9:* An optional UNCITRAL-inspired adjudication clause previously considered as `Ziff. 9.3` has been moved out of the normative text into `docs/04-disputes-and-arbitration.md`. Under Swiss debt-enforcement law, a private adjudicator's decision is **not** an enforceable title (*Rechtsöffnungstitel*) under `Art. 80 SchKG`, nor is it an arbitral award under Chapter 12 IPRG or the New York Convention absent a statutory or institutional arbitration mechanism.

---

### 10. Schlussbestimmungen

10.1 Sollten einzelne Bestimmungen dieser Geschäftsbedingungen ganz oder teilweise unwirksam sein oder werden, bleibt die Wirksamkeit der übrigen Bestimmungen unberührt.

10.2 Frühere Fassungen dieser Geschäftsbedingungen werden von der Gesellschaft unter [URL/Archiv] archiviert und mit ihrer jeweiligen Prüfsumme dokumentiert.
