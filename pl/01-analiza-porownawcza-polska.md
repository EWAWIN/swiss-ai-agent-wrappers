# Analiza porównawcza — perspektywa prawa polskiego (`pl/`)

> **Status:** `v0.9-RFC` | `WERSJA ROBOCZA DO KONSULTACJI — NIE DO STOSOWANIA PRODUKCYJNEGO — NIE STANOWI PORADY PRAWNEJ`  
> **Autorka:** Ewa Winarska-Rybska, attorney-at-law (adwokat, Poland) | **Licencja:** CC BY 4.0  
> **Stan prawny i weryfikacja ELI/ISAP:** 22 grudnia 2026 r.

---

## 1. Przenoszalność konstrukcji na grunt prawa polskiego

Konstrukcja standardu `swiss-ai-agent-wrappers` jest przenoszalna, ponieważ opiera się na instytucjach, które prawo polskie zna w niemal lustrzanym kształcie:

- **Organ wyłącznie ludzki, system jako narzędzie:** Osoba prawna działa przez swoje organy w sposób przewidziany w ustawie i w opartym na niej statucie (**art. 38** ustawy z dnia 23 kwietnia 1964 r. — Kodeks cywilny, **t.j. [Dz.U. z 2026 r. poz. 795](https://eli.gov.pl/eli/DU/2026/795/ogl)**, dalej: **KC**). Członkiem zarządu spółki kapitałowej może być wyłącznie osoba fizyczna mająca pełną zdolność do czynności prawnych (**art. 18 § 1** ustawy z dnia 15 września 2000 r. — Kodeks spółek handlowych, **t.j. [Dz.U. z 2024 r. poz. 18 ze zm.](https://eli.gov.pl/eli/DU/2024/18/ogl)**, dalej: **KSH**). Zapewnia to identyczny fundament jak w prawie szwajcarskim: *człowiek jako organ, system AI jako narzędzie*.
- **Oświadczenia woli w postaci elektronicznej i odpowiedzialność za pomocników:** Oświadczenie woli może zostać wyrażone również w postaci elektronicznej (**art. 60** oraz **art. 61 § 2 KC**). Za działania i zaniechania osób, z których pomocą zobowiązanie wykonywa lub którym wykonanie zobowiązania powierza, dłużnik odpowiada jak za własne działanie lub zaniechanie (**art. 474 KC**) — jest to funkcjonalny odpowiednik szwajcarskiego `Art. 101 OR`, obejmujący w doktrynie również posłużenie się systemem zautomatyzowanym.
- **Dostępne wehikuły kapitałowe:** Nośnikiem w prawie polskim może być:
  - **spółka z ograniczoną odpowiedzialnością** (kapitał zakładowy minimum `5 000 zł`, **art. 154 § 1 KSH**), albo
  - **prosta spółka akcyjna (PSA)** — dla iteracyjnych projektów technologicznych szczególnie elastyczna, z kapitałem akcyjnym od `1 zł` (**art. 300^1** oraz **art. 300^3 § 1 KSH**) i możliwością powołania rady dyrektorów.
- **Analogiczna granica regulacyjna (AML i usługi płatnicze):**
  - Ustawa z dnia 1 marca 2018 r. o przeciwdziałaniu praniu pieniędzy oraz finansowaniu terroryzmu (**t.j. [Dz.U. z 2025 r. poz. 644 ze zm.](https://eli.gov.pl/eli/DU/2025/644/ogl)**) wyznacza katalog instytucji obowiązanych (analogicznie do szwajcarskiej `GwG`).
  - Świadczenie usług płatniczych na rzecz osób trzecich wymaga uzyskania zezwolenia KNF lub wpisu do rejestru KNF na podstawie ustawy z dnia 19 sierpnia 2011 r. o usługach płatniczych (**t.j. [Dz.U. z 2026 r. poz. 623 ze zm.](https://eli.gov.pl/eli/DU/2026/623/ogl)**, w szczególności `art. 4 ust. 1` oraz `art. 60 ust. 1`). Działalność na własny rachunek i z majątku własnego wehikułu pozostaje poza reżimem usług płatniczych.

---

## 2. Dlaczego jurysdykcją referencyjną standardu pozostaje Szwajcaria

Mimo dużej zbieżności dogmatycznej, jurysdykcją wzorcową dla `v0.9-RFC` pozostaje Szwajcaria z trzech względów praktycznych:
1. **Arbitraż międzynarodowy:** Rozdział 12 szwajcarskiej ustawy o prawie prywatnym międzynarodowym (`IPRG`, `Art. 176–194`) oraz restrykcyjna praktyka Trybunału Federalnego czynią szwajcarską siedzibę arbitrażu najbardziej przewidywalną w Europie, co dla transgranicznych sporów maszynowych rozstrzyganych dokumentowo ma znaczenie kluczowe.
2. **Ekosystem rejestrowy (kanton Zug i Zurych):** Szwajcarskie rejestry handlowe i praktycy notarialni przeszli już pełną ścieżkę konstrukcji technologicznych (m.in. fundacje i spółki protokołowe), dzięki czemu nietypowy cel spółki obejmujący działanie przez systemy autonomiczne nie budzi systemowego oporu.
3. **Neutralność i rozpoznawalność w obrocie międzynarodowym:** Szwajcarska GmbH z obowiązkowym reprezentantem zamieszkałym w Szwajcarii (`Art. 814 Abs. 3 OR`) jest natychmiast rozpoznawalna dla kontrahentów B2B w Europie, USA i Azji.

Odrębna polska adaptacja standardu (obejmująca szczegółową analizę zdatności arbitrażowej, formy zapisu na sąd polubowny w KPC oraz praktyki rejestrowej KRS dla sp. z o.o. i PSA) jest planowana jako osobne opracowanie.
