# Systemreglement (Variant B — Internal System Regulations, DE)

**Organisationsreglement für den Einsatz autonomer Systeme gemäss Art. 810 OR**

> **Status:** `v0.9-RFC` | `WORKING DRAFT — NOT FOR PRODUCTION USE — NOT LEGAL ADVICE`  
> **Author:** Ewa Winarska-Rybska, attorney-at-law (adwokat, Poland) | **License:** CC BY 4.0  
> **Language:** Normative provisions in Swiss legal German (Swiss `ss` orthography); concise commentary in English.  
> **Adopted by:** Board resolution of the Managing Directors (*Geschäftsführung*) pursuant to Art. 5 Abs. 3 and Art. 6 Abs. 2 of the Articles of Association.

---

## Präambel

Gestützt auf Art. 5 Absatz 3 und Art. 6 der Statuten sowie in Wahrnehmung ihrer unübertragbaren Pflichten zur Oberaufsicht (Art. 810 OR) erlässt die Geschäftsführung dieses Systemreglement (Organisationsreglement für den Einsatz autonomer Systeme gemäss Art. 810 OR). Es dient der sorgfältigen Auswahl, Instruktion und Überwachung der von der Gesellschaft eingesetzten autonomen Systeme (cura in eligendo, instruendo et custodiendo) und dokumentiert die Grundlagen der diesbezüglichen Entscheidungen der Geschäftsführung.

*Commentary:* Documents management's compliance with the three *curae* and builds the evidentiary record for the Business Judgment Rule (`BGE 139 III 24`) and director liability defence (`Art. 754 Abs. 2` in conjunction with `Art. 827 OR`).

---

## § 1 — Begriffe

In diesem Reglement bedeuten:
a) **autonomes System:** ein automatisiertes System im Sinne von Art. 6 der Statuten, einschliesslich Systemen der künstlichen Intelligenz, das ohne Einzelanweisung einer natürlichen Person rechtserhebliche Handlungen vornehmen kann;
b) **Signaturschlüssel:** das kryptografische Mittel, mit dem ein autonomes System Erklärungen der Gesellschaft technisch bestätigt;
c) **Geschäftsbedingungen:** die von der Gesellschaft veröffentlichten Bedingungen für Geschäfte, die durch autonome Systeme geschlossen werden, einschliesslich deren maschinenlesbarer Fassung;
d) **Freigabe:** die vorgängige Zustimmung einer gemäss § 5 bezeichneten natürlichen Person zu einem einzelnen Geschäft.

---

## § 2 — Identifikation, Evaluation und Versionswechsel

1 Die Gesellschaft führt ein Verzeichnis der eingesetzten autonomen Systeme mit Angabe von eindeutiger Systemkennung (Agent ID), Bezeichnung, Version, Anbieter des zugrunde liegenden Modells und Einsatzbereich.

2 Vor dem erstmaligen Einsatz sowie vor jedem wesentlichen Versionswechsel evaluiert die Geschäftsführung das autonome System hinsichtlich Eignung, Zuverlässigkeit, Sicherheit und Risiken und hält das Ergebnis samt Entscheidgrundlagen schriftlich fest. Eine einmal erteilte Einsatzfreigabe geht bei einem wesentlichen Versionswechsel nicht automatisch auf die neue Version über (Grundsatz der nicht vererbten Autonomie); bis zur erneuten schriftlichen Freigabe durch die Geschäftsführung wird das System automatisch auf den Status «SUSPENDED» gesetzt oder auf Geschäfte mit vorgängiger Einzelfreigabe gemäss § 5 beschränkt.

2a Als wesentlicher Versionswechsel im Sinne von Absatz 2 gelten namentlich:
a) der Wechsel des zugrunde liegenden Modells oder Modellanbieters;
b) ein grösseres Modell- oder Gewichtungs-Update, das das Entscheidungs- oder Risikoprofil verändert;
c) wesentliche Änderungen der Systemarchitektur, der Werkzeugeinbindung (Tool-Berechtigungen) oder der massgeblichen Steuerungsanweisungen;
d) der Wechsel der Betriebs- oder Hosting-Umgebung, soweit dadurch Datensicherheit, Protokollierung oder Determinismus betroffen sind.

3 Im Geschäftsverkehr legt die Gesellschaft offen, dass Erklärungen durch ein autonomes System abgegeben werden.

*Commentary:* Operationalises *cura in eligendo* and the **Model Change Rule** (*no inherited autonomy*), preventing silent upstream model swaps from inheriting prior board approval.

---

## § 3 — Zulässige Geschäftsarten, Hochrisikoklauseln und Unteragenten

1 Autonome Systeme dürfen ausschliesslich folgende Geschäfte selbständig abschliessen: [abschliessender Katalog, z.B.: a) Erwerb und Verkauf von (Warengruppe/Dienstleistung); b) Abschluss von Nutzungsverträgen für digitale Dienste bis zur Limite gemäss § 4; c) Erteilung und Annahme von Angeboten innerhalb der Kategorien a–b].

2 Geschäfte ausserhalb des Katalogs nach Absatz 1 sowie Geschäfte, die Immobilien, Beteiligungen, Kredite, Bürgschaften oder Prozesshandlungen zum Gegenstand haben, bedürfen in jedem Fall der Freigabe gemäss § 5.

2a Selbst innerhalb der gemäss Absatz 1 zulässigen Geschäftsarten bedürfen Verträge und Erklärungen in jedem Fall der vorgängigen Freigabe gemäss § 5, sofern sie eine der folgenden Hochrisikoklauseln enthalten:
a) eine unbegrenzte Haftung oder unbegrenzte Freistellungsverpflichtung der Gesellschaft;
b) die Übertragung, Einräumung ausschliesslicher Nutzungsrechte oder Verpfändung von Immaterialgüterrechten der Gesellschaft;
c) Exklusivitäts-, Alleinbezugs- oder Konkurrenzverbotsabreden;
d) automatische Vertragsverlängerungen mit einer Bindungsdauer von mehr als [12 Monaten] oder Kündigungsfristen von mehr als [3 Monaten];
e) einseitige Preis- oder Bedingungsänderungsrechte zugunsten der Gegenpartei;
f) eine Abweichung vom anwendbaren schweizerischen Recht oder der Streiterledigungsklausel gemäss § 10, einschliesslich der Vereinbarung eines ausländischen Gerichtsstands.

3 Autonomen Systemen ist es untersagt, eigenständig Unteragenten (Sub-Agents) einzusetzen, Aufgaben an nachgelagerte autonome Systeme oder externe Agentenketten zu delegieren oder Drittsystemen Vollmachten oder Signaturberechtigungen einzuräumen, es sei denn, die Geschäftsführung hat das jeweilige Unter- oder Drittsystem vorgängig schriftlich genehmigt, dessen Grenzen festgelegt und es im Verzeichnis gemäss § 2 Absatz 1 sowie im veröffentlichten Verzeichnis gemäss § 8 Absatz 1 eingetragen.

*Commentary:* Operationalises *cura in instruendo* through an exhaustive positive catalogue, explicit **Contract Risk Classes** (`Abs. 2a`), and a strict **Sub-Agent Prohibition** (`Abs. 3`).

---

## § 4 — Limiten und deterministische Kontrollschicht (Transaction Commit Gate)

1 Für selbständige Geschäfte autonomer Systeme gelten folgende Limiten:
a) je Einzelgeschäft: CHF [5 000];
b) je Kalendertag: CHF [20 000];
c) je Kalendermonat: CHF [100 000].

2 Teilgeschäfte, die wirtschaftlich ein einheitliches Geschäft bilden, werden für die Limitenberechnung zusammengerechnet.

3 Die Einhaltung des Katalogs gemäss § 3 sowie der Limiten gemäss Absätzen 1 und 2 wird durch eine deterministische technische Kontrollschicht ausserhalb des Sprachmodells und seiner Eingabeanweisungen (Transaction Commit Gate) zwangsweise durchgesetzt. Ein automatisierter Vertragsabschluss ohne vorgängige menschliche Freigabe ist technisch ausschliesslich für strukturierte, von der Geschäftsführung vorgängig genehmigte Vertragsvorlagen und Schemata zulässig, welche die Anforderungen gemäss § 3 Absätze 1 bis 2a einhalten. Jeder Vertrag im Freitext, jede nicht genehmigte Klauselabweichung sowie sämtliche fremden Allgemeinen Geschäftsbedingungen der Gegenpartei werden durch das Transaction Commit Gate automatisch blockiert und zwingend zur Freigabe gemäss § 5 eskaliert. Eine blosse Instruktion innerhalb des Sprachmodells genügt nicht.

*Commentary:* Explicitly avoids the technical fallacy of claiming that a deterministic non-LLM layer can reliably parse arbitrary free-text contracts for high-risk clauses. Automated commitment is strictly limited to structured, pre-approved templates; all free text and counterparty terms escalate to a human reviewer.

---

## § 5 — Freigabe (Human-in-the-Loop)

1 Geschäfte über den Limiten gemäss § 4, ausserhalb des Katalogs gemäss § 3 Absatz 1, im Freitext oder unter fremden Allgemeinen Geschäftsbedingungen gemäss § 4 Absatz 3 sowie Geschäfte mit Klauseln gemäss § 3 Absätze 2 und 2a kommen nur zustande, wenn eine von der Geschäftsführung bezeichnete natürliche Person das Geschäft vorgängig freigibt und die technische Kontrollschicht gemäss § 4 Absatz 3 die Ausführung erst nach Vorliegen eines kryptografisch überprüfbaren Freigabe-Tokens zulässt.

2 Die Geschäftsführung bezeichnet die freigabeberechtigten Personen und regelt deren Stellvertretung. Ohne Freigabe innerhalb von [24 Stunden] gilt das Geschäft als nicht genehmigt.

3 Die Geschäftsführung dokumentiert die Parameter der Systeme, die genehmigten Vertragsvorlagen und deren Änderungen einschliesslich der Entscheidgrundlagen schriftlich.

---

## § 6 — Signaturschlüssel und vollständige Deautorisierung

1 Die Geschäftsführung regelt Erzeugung, Aufbewahrung, Verwendung und Widerruf der Signaturschlüssel. Der Zugriff ist auf das erforderliche Minimum zu beschränken.

2 Bei Verdacht auf Verlust der Kontrolle über einen Signaturschlüssel oder bei jeder dauerhaften Ausserbetriebnahme eines autonomen Systems ist das betroffene System unverzüglich stillzulegen und vollständig zu deautorisieren. Die vollständige Deautorisierung umfasst mindestens:
a) den sofortigen Widerruf der Signaturschlüssel;
b) die Sperrung sämtlicher API-Schlüssel und Systemzugangsdaten;
c) den Widerruf aller OAuth-Tokens und delegierten Sitzungen;
d) die Trennung sämtlicher Zahlungsschnittstellen und Zahlungsberechtigungen;
e) die unverzügliche Umstellung des veröffentlichten Betriebsstatus gemäss § 8 Absatz 1 auf «REVOKED» sowie die zeitgestempelte Protokollierung gemäss § 7.

*Commentary:* **Complete De-authorisation Checklist** prevents a revoked signing key from leaving live OAuth sessions, API keys, or payment rails active.

---

## § 7 — Aufzeichnung, Beweissicherung und Eskalation rechtserheblicher Mitteilungen

1 Jedes durch ein autonomes System angebahnte oder geschlossene Geschäft wird manipulationssicher (kryptografisch verkettet) aufgezeichnet mit: Zeitpunkt, Gegenpartei, wesentlichem Inhalt, angewendeter Fassung der Geschäftsbedingungen und deren Prüfsumme sowie den massgeblichen Systemereignissen. Zur Stärkung der Beweiswirkung gemäss den Geschäftsbedingungen stellt das System der Gegenpartei bei Geschäftsabschluss eine kryptografisch signierte Quittung mit dem zugehörigen Prüfsumme-Nachweis (Hash-Quittung) aus oder verankert den Prüfsummen-Digest bei einem unabhängigen Zeitstempeldienst.

1a Rechtserhebliche Mitteilungen, die bei einem autonomen System eingehen — insbesondere Mängelrügen, Kündigungen, Haftungsansprüche, Mahnungen, behördliche Verfügungen oder Hinweise auf Rechtsverletzungen (Knowledge Events) — werden automatisiert als solche gekennzeichnet, unverzüglich im Verzeichnis gemäss Absatz 1 protokolliert und innert längstens [24 Stunden] — bei fristgebundenen oder eilbedürftigen Mitteilungen innert [4 Stunden] — an die Geschäftsführung oder eine von ihr bezeichnete verantwortliche Stelle eskaliert.

2 Die Aufzeichnungen werden während [zehn] Jahren aufbewahrt und so geführt, dass sie in einem Verfahren als Beweismittel verwendet werden können. Frühere Fassungen der Geschäftsbedingungen, der genehmigten Vertragsvorlagen und dieses Reglements werden archiviert.

*Commentary:* Operationalises *cura in custodiendo* and knowledge attribution (*Wissenszurechnung*), aligned with the 10-year commercial accounting retention period (`Art. 958f OR`) and the evidentiary framework in `Geschäftsbedingungen` `Ziff. 5.2`.

---

## § 8 — Veröffentlichung und externes Autorisierungsverzeichnis

1 Die Gesellschaft veröffentlicht am in den Statuten vorgesehenen Ort ein maschinenlesbares, extern abrufbares Autorisierungsverzeichnis und hält dieses laufend aktuell. Das Verzeichnis verknüpft für jedes eingesetzte autonome System eindeutig:
a) die eindeutige Systemkennung (Agent ID);
b) den oder die aktiven öffentlichen kryptografischen Schlüssel;
c) den zulässigen Geschäftskatalog gemäss § 3, die Limiten gemäss § 4 sowie die jeweils geltende Fassung und Prüfsumme der Geschäftsbedingungen;
d) den aktuellen, in Echtzeit nachgeführten Betriebsstatus («ACTIVE», «SUSPENDED» oder «REVOKED») samt Zeitstempel der letzten Aktualisierung.

1a Erklärungen eines autonomen Systems, die abgegeben werden, während dessen veröffentlichter Status «SUSPENDED» oder «REVOKED» lautet, sind von der Autorisierung der Gesellschaft nicht gedeckt; auf diese Rechtsfolge ist in den Geschäftsbedingungen ausdrücklich hinzuweisen.

2 Änderungen wirken für Geschäfte, die nach ihrer Veröffentlichung angebahnt werden.

3 Bei Geschäften zwischen einem autonomen System der Gesellschaft und einem autonomen System einer Gegenpartei (Agent-to-Agent) darf das System der Gesellschaft einen Vertragsabschluss nur vornehmen, nachdem es Identität, veröffentlichten Betriebsstatus («ACTIVE») und Befugnisgrenzen des Gegensystems maschinenlesbar geprüft hat. Widersprechende Allgemeine Geschäftsbedingungen der Gegenseite werden nicht automatisch Vertragsbestandteil; bei einem Bedingungskonflikt erfolgt kein automatischer Abschluss, sondern eine Eskalation zur Freigabe gemäss § 5, sofern nicht beide Systeme dieselbe genehmigte Bedingungsfassung kryptografisch bestätigen.

---

## § 9 — Finanzflüsse, Zahlungsempfänger-Prüfung und Sanktionskonformität

1 Autonome Systeme verfügen ausschliesslich über Vermögenswerte der Gesellschaft und handeln in deren Namen und auf deren Rechnung.

2 Untersagt sind namentlich:
a) die Entgegennahme, Aufbewahrung oder Weiterleitung von Vermögenswerten Dritter;
b) Zahlungsdienste für Dritte sowie das Geld- oder Wertübertragungsgeschäft;
c) die Aufbewahrung fremder Signatur- oder Kryptoschlüssel;
d) Treuhand- und Escrow-Funktionen.

3 Eingehende Zahlungen sind ausschliesslich Entgelte für Leistungen der Gesellschaft und werden über bewilligte Zahlungsdienstleister abgewickelt.

3a Ausgehende Zahlungen dürfen durch autonome Systeme ausschliesslich an Zahlungsempfänger ausgelöst werden, die mit der vertraglichen Gegenpartei identisch sind und deren Zahlungsverbindung (Bankkonto oder Wallet-Adresse) vorgängig in einer von der Geschäftsführung genehmigten Positivliste (Whitelist) erfasst wurde. Jede Änderung der Zahlungsverbindung oder Umleitung einer Zahlung an einen Dritten oder auf ein nicht gelistetes Konto — ungeachtet der Art der Mitteilung — ist technisch gesperrt und bedarf der vorgängigen Freigabe gemäss § 5 nach unabhängiger Verifizierung ausserhalb des laufenden Kommunikationskanals (Out-of-Band).

3b Vor jedem verbindlichen Geschäftsabschluss und vor jeder Zahlungsauslösung prüft die technische Kontrollschicht die Gegenpartei sowie den wirtschaftlich berechtigten Zahlungsempfänger automatisiert gegen die geltenden Sanktionslisten des Staatssekretariats für Wirtschaft (SECO, gestützt auf das EmbG) sowie allfällig anwendbare internationale Sanktionslisten. Bei einem Treffer, einem Teilmatch oder unklarer Datenlage wird der Vorgang technisch blockiert und unverzüglich an die Geschäftsführung eskaliert.

4 Die Geschäftsführung überwacht laufend, ob die Tätigkeit der Gesellschaft die Schwellen der Berufsmässigkeit nach Art. 7 GwV erreicht (namentlich: Bruttoerlös aus finanzintermediärer Tätigkeit über CHF 50 000 pro Jahr; Geschäftsbeziehungen mit mehr als 20 Vertragsparteien; Verfügungsmacht über fremde Vermögenswerte über CHF 5 Mio.; Transaktionsvolumen über CHF 2 Mio. pro Jahr) **sowie ob ein schwellenlos berufsmässiges Geld- oder Wertübertragungsgeschäft nach Art. 9 GwV** vorliegt, und leitet erforderlichenfalls vorgängig die aufsichtsrechtliche Unterstellung ein.

*Commentary:* Reflects the live Fedlex verification of `SR 955.01 GwV` (Stand 1.10.2026): `Art. 9 GwV` classifies money or value transmission as professional **without any monetary or counterparty threshold** (sole narrow exception: exclusively for closely related persons with gross revenue `<= CHF 50 000/year`).

---

## § 10 — Anwendbares Recht und Streiterledigung

1 Die Geschäftsbedingungen sehen für Geschäfte autonomer Systeme die Anwendung materiellen schweizerischen Rechts unter Ausschluss des Kollisionsrechts (insbesondere der Verweisungsnormen des IPRG) sowie des Übereinkommens der Vereinten Nationen über Verträge über den internationalen Warenkauf (CISG) vor.

2 Für Streitigkeiten bis zu einem Streitwert von CHF [5 000] sehen die Geschäftsbedingungen ein internes Beschwerdeverfahren vor; dessen Entscheid bindet die Gesellschaft, nicht jedoch die Gegenpartei.

3 Für nicht erledigte Streitigkeiten bis zu einem Streitwert von CHF [30 000] sehen die Geschäftsbedingungen die ausschliessliche Zuständigkeit der ordentlichen staatlichen Gerichte am Sitz der Gesellschaft in der Schweiz vor (vereinfachtes Verfahren gemäss Art. 243 Abs. 1 ZPO).

4 Für Streitigkeiten mit einem Streitwert über CHF [30 000] sehen die Geschäftsbedingungen ein Schiedsverfahren gemäss der Internationalen Schweizerischen Schiedsordnung des **Swiss Arbitration Centre** vor (Einzelschiedsrichter; beschleunigtes Verfahren gemäss Art. 42; Sitz in [Zürich / Zug], Schweiz; Verfahren auf Basis der Akten, sofern keine Partei eine mündliche Verhandlung verlangt; Verfahrenssprache [Englisch / Deutsch]).

5 Gegenüber Konsumentinnen und Konsumenten bleiben zwingende gesetzliche Gerichtsstände und Schutzvorschriften vorbehalten; die Absätze 2 bis 4 gelten insoweit nur, als sie gesetzlich zulässig sind.

*Commentary:*  
- Preserves Chapter 12 IPRG (`Art. 176 IPRG`) as *lex arbitri* by excluding only conflict-of-laws rules (*Kollisionsrecht*), never the IPRG as a whole.  
- Uses the official post-2021 institution name (**Swiss Arbitration Centre**) and unambiguous language placeholder `[Englisch / Deutsch]`.  
- Calibrated to `Swiss Rules 2021 Appendix B` (`CHF 4,500` Registration Fee + `CHF 6,000` Provisional Deposit = `CHF 10,500` minimum entry outlay): disputes up to `CHF 30 000` go to ordinary state courts under `Art. 243 Abs. 1 ZPO`.  
- *Note on optional adjudication:* An optional UNCITRAL-inspired adjudication tier has been deliberately removed from the normative text and moved to commentary (`docs/04-disputes-and-arbitration.md`), because a private adjudicator's decision is **not** an enforceable debt-collection title (*Rechtsöffnungstitel*) under `Art. 80 SchKG` nor a New York Convention arbitral award without a dedicated institutional framework.

---

## § 11 — Störfälle und Stilllegung

1 Die Geschäftsführung stellt sicher, dass jedes autonome System jederzeit unverzüglich stillgelegt werden kann (Notabschaltung).

2 Das System wird unverzüglich stillgelegt (Statuswechsel auf «SUSPENDED» oder «REVOKED» gemäss § 8 Absatz 1) bei:
a) Anzeichen systematischer Fehlfunktion;
b) Überschreitung oder Umgehung der Limiten oder des Transaction Commit Gate;
c) Verdacht auf Kompromittierung eines Signaturschlüssels oder sonstiger Zugangsdaten;
d) behördlicher Anordnung oder Sanktionsverdacht gemäss § 9 Absatz 3b;
e) konkretem Verdacht auf gezielte Manipulation durch Dritte, insbesondere Prompt-Injection oder sonstige feindliche Eingaben (Adversarial Input), welche das Entscheidungsverhalten oder die Sicherheitsgrenzen des Systems beeinträchtigen könnten.

2a Im Falle einer vorübergehenden Stilllegung («SUSPENDED») erfolgt eine Wiederinbetriebnahme erst nach Ursachenanalyse, Behebung der Schwachstelle und schriftlicher Freigabe durch die Geschäftsführung. Bei dauerhafter Stilllegung («REVOKED») ist unverzüglich die vollständige Deautorisierung gemäss § 6 Absatz 2 durchzuführen.

3 Vor dem Zeitpunkt der Statusumstellung **rechtswirksam abgeschlossene** Geschäfte werden nach Treu und Glauben abgewickelt, sofern der Abwicklung weder ein Sanktionshindernis gemäss § 9 Absatz 3b noch eine nachgewiesene Manipulation durch die Gegenpartei (insbesondere Prompt-Injection) entgegensteht; betroffene Gegenparteien werden unverzüglich informiert.

---

## § 12 — Änderungen

Dieses Reglement kann von der Geschäftsführung jederzeit durch Beschluss geändert werden. Änderungen werden versioniert, archiviert und gemäss § 8 veröffentlicht.
