# Urgesten und Lautsymbolik: externe Evidenzlage als eigene Ebene

**Datum:** 9. Dezember 2026  
**Status:** Arbeitspapier, Prüfstand. **Keine Kanonquelle** – die Matrix ändert keine Urgeste, keine Bedeutungsrichtung und keinen Laut.  
**Anlass:** `external-tasks/done/EXT-KG-MISH-20261208-001.md`  
**Grundlage:** Research Candidate `RES-20261005-FBD8417A` im Knowledge Graph (`kueper-knowledge-graph/research/candidates/RES-20261005-FBD8417A.md`, Status candidate / non-canonical, Evidence-Score 0.87).  
**Öffentliche Darstellung:** `src/pages/proto-mishkenaz.astro` (kurzer Hinweis unter der Gestentabelle).  
**Muster:** `docs/abgleich/2026-11-16-r1-artikulatorische-phonologie-v01.md`.

## 1. Zweck und Abgrenzung

Die Statusspalte in `proto-mishkenaz.astro` führt modellinterne Werte („Arbeitsmodell“, „kanonische Zuordnung“, „Artikulationsort zu präzisieren“, „phonetische Realisierung offen“). Sie sagt nichts darüber, ob eine Zuordnung von außen – durch sprachvergleichende oder experimentelle Lautsymbolik-Forschung – teilweise motiviert ist. Dieses Papier legt dafür eine **zweite, getrennte Ebene** an.

Drei Ebenen bleiben auseinander:

1. **Reale Phonetik:** Die artikulatorischen Beschreibungen der Urgesten (bilabialer Nasal, velare Artikulation, laterale Position usw.) sind real-phonetisch beschreibbar.
2. **Kanonische Setzung:** Die Kopplung einer Geste an eine Bedeutungsrichtung (Bindung, Schwelle, Mangel, Nullpunkt …) ist eine bewusste sprachkünstlerische Entscheidung des Mishkenaz-Modells. Sie ist weder empirisch geprüft noch in dieser Form prüfbar.
3. **Externe Evidenzlage (dieses Papier):** Ob und auf welcher Dimension reale Lautsymbolik-Befunde in dieselbe Richtung weisen.

Die globale Formulierung der Seite – „Gestaltungshypothese, nicht sprachwissenschaftlicher Nachweis einer universalen Lautbedeutung“ – bleibt richtig. Die Matrix präzisiert sie nur.

**Kurzformel:** Physiologie → Lautraum ist real; Lautraum → Bedeutung ist im Mishkenaz-Modell kanonisch; empirische Lautsymbolik liefert höchstens eine schwache, domänenspezifische Teilmotivation – keine Ableitung.

## 2. Was die Forschung trägt – und was nicht

Nach dem Candidate gilt Nicht-Arbitrarität als **graduell, statistisch und domänenspezifisch**, nicht als System universeller Laut-Bedeutungs-Gesetze (Dingemanse et al. 2015: Arbitrarität, Ikonizität und Systematizität koexistieren). Relativ belastbare Anker:

- **Vokal-Größen-Symbolik:** hohe/vordere Vokale → „klein“, tiefe/hintere und gerundete → „groß“ (Sapir 1929; Ultan 1978; Elsen, Németh & Kovács 2021; Frequenzcode nach Ohala 1984).
- **Form/Rundheit (bouba/kiki):** über viele Sprachen und Schriftsysteme robust, aber nicht universell – Null-Effekte in Rumänisch, Türkisch und Mandarin (Ćwiek et al. 2022).
- **Verwandtschaftsterme:** In der phylogenetisch kontrollierten Kinbank-Analyse (Passmore et al. 2023) sind `/n/` und `/ŋ/` mit „Mutter“, `/p/` und `/t/` mit „Vater“ verbunden; **`/m/` ist nicht mutterspezifisch**.
- **Grundwortschatz-Bias:** Blasi et al. (2016) fanden 74 Laut-Bedeutungs-Signale. Die Robustheitsprüfung von Blum (2025/2026) an den Makrokonzept-Befunden von Erben Johansson et al. (2020) lässt bei Kontrolle arealer und phylogenetischer Abhängigkeiten nur einen kleinen Kern um Pronomina und Körperteile stabil.

**Unsicherheit:** mittel. Die Richtung (es gibt schwache Nicht-Arbitrarität) ist gut gestützt, konkrete Einzelzuordnungen sind es nicht. Gegenbefunde: Umkehrung der Größen-Symbolik im Bahnar (Diffloth 1994), sprachspezifische Ausfälle (Suganuma et al.; Koreanisch), Methodenkritik (Westbury 2005/2018), kein Konsens über den Mechanismus (Sidhu & Pexman 2018).

## 3. Matrix

Einstufungen: **extern teilgestützt** – ein realer Lautsymbolik-Befund weist in eine verwandte Richtung, meist auf einer anderen oder engeren Dimension als die Kanonrichtung; **kanonische Setzung** – keine direkte externe Stützung; **ohne externe Stützung bzw. orthogonal** – die Forschung belegt für diesen Lauttyp etwas anderes, teils Gegenläufiges.

| Urgeste | Mishkenaz-Richtung (Kanon, unverändert) | Externe Evidenzlage | Einstufung | Quelle |
|---|---|---|---|---|
| `Ah` | Raumgeben, Weite | Tiefes `/a/` → „groß“; stärkster Vokalanker | extern teilgestützt (Weite/Größe) | Sapir 1929; Ultan 1978; Elsen et al. 2021 |
| `Oh` | Offenheit, Staunen, Weite | Rundung und Rückverlagerung tragen trennbar zu „größer“ bei; `/o/` am größten bewertet. „Staunen“ nicht belegt | extern teilgestützt (Weite/Größe, nicht „Staunen“) | Elsen et al. 2021; Ohala 1984 |
| `Ma` | Bindung, Nähren | Nasal ↔ Mutter nur für `/n/`, `/ŋ/`; „breasts“ + `/m/`, `/u/` im Grundwortschatz (Robustheit nicht gesichert); Stillen-Hypothese. **`/m/` nicht mutterspezifisch** | extern teilgestützt, **mit Einschränkung**: keine Gleichung `/m/` = Mutter | Passmore et al. 2023; Blasi et al. 2016; Jakobson 1960 |
| `Pa` | Impuls, Echo | Oralplosive `/p/`, `/t/` → Vater; stimmlose Plosive → „scharf“; „Echo“ nicht getestet | extern teilgestützt (über Plosiv) | Passmore et al. 2023; Ćwiek et al. 2022 |
| `Il` | Bewegung, Suche, offene Entfaltung | `/l/` ↔ glatt/fließend/Bewegung, vor allem englische Phonästheme; `/l/` ↔ „tongue“. „Suche“ nicht belegt | extern teilgestützt (Bewegung; sprachspezifisch, englischlastig) | Bergen 2004; Hamano 1998; Blasi et al. 2016 |
| `Om` | Stimmigkeit, tragende Passung | Keine Evidenz für Vokal + Nasal-Coda als „Passung“; Nasalmuster betreffen Körperteile und Pronomina | kanonische Setzung | Blasi et al. 2016; Blum 2025/2026 |
| `Auv` | Tragen, fließende Tiefe | Allenfalls schwache Größen-Anlage über `/a/` + `/u/` | kanonische Setzung (schwach) | Elsen et al. 2021 |
| `Avi` | Leere, Nullpunkt, offene Möglichkeit | Schwa `ə` ist der reduzierte Zentralvokal; keine Lautsymbolik-Evidenz | kanonische Setzung (rein modellintern) | Candidate §D |
| `Bi` | Ansatzpunkt, Quelle | `/i/` → „klein“; „Quelle/Ansatzpunkt“ nicht belegt | kanonische Setzung (schwach) | Sapir 1929; Elsen et al. 2021 |
| `Sa` | Schwelle, Bruch, Übergang | Frikative werden mit „weich/sanft/klein“ verbunden – Gegenteil von „Bruch“ | ohne externe Stützung, **gegenläufig** | Klink 2000; Elsen et al. 2021 |
| `Ku` | Hohlraum, Mangel, Suche | `/k/` → „klein/scharf“; `/u/` → „rund/groß/dunkel“. „Hohlraum/Mangel“ nicht belegt | ohne externe Stützung, **orthogonal** | Ćwiek et al. 2022; Suganuma et al.; Elsen et al. 2021 |
| `Ta` | Gegenüber, Grenze, das Andere | `/t/` → Vater; stimmlose Plosive → „scharf“. „Grenze/das Andere“ nicht belegt | ohne externe Stützung, **orthogonal** | Passmore et al. 2023; Ćwiek et al. 2022 |

**Bilanz:** 5 extern teilgestützt (Ah, Oh, Ma, Pa, Il), 4 kanonische Setzung (Om, Auv, Avi, Bi), 3 ohne externe Stützung bzw. orthogonal (Sa, Ku, Ta). Keine Zuordnung ist „widerlegt“ – kanonische Setzungen sind nicht falsifizierbar. Auch bei den teilgestützten Gesten trifft der Befund meist nur einen Teil der Richtung (Größe statt „Staunen“, Bewegung statt „Suche“).

## 4. Folgen für die Arbeit

- **Statusspalten getrennt halten.** Die modellinterne Statusspalte in `proto-mishkenaz.astro` bleibt, wie sie ist. Wo künftig eine Evidenzangabe gezeigt wird, steht sie in einer **eigenen** Spalte mit den drei Werten oben.
- **Wörterbuch und Vektoren:** Assoziationsseiten übernehmen keine Lautsymbolik-Behauptungen, die über diese Matrix hinausgehen. Besonders: kein „`/m/` bedeutet Mutter“, keine Herleitung von „Schwelle/Bruch“ aus Frikativen, keine von „Grenze“ aus `/t/`.
- **Designheuristik, kein Beleg:** Dass Ah, Oh, Ma, Pa und Il an reale Bias „andocken“, darf als Gestaltungshilfe dienen, nicht als Begründung der Kanonbedeutung (vgl. Abschnitt 5 des Phonologie-Papiers: keine empirische Ableitung von Bedeutung aus Körperlichkeit).
- **Modell-Offenheit statt empirischer Offenheit:** Marker wie „Bi … historisch zu prüfen“ oder „Auv … phonetische Realisierung offen“ sind Fragen des Modellausbaus, keine offenen empirischen Fragen.

## 5. Offene Punkte (nicht in diesem Papier entschieden)

1. Überlebt der Körperteil-/Pronomen-Kern strengere Modelle, und gehören `breast → /m/`, `nose → /n/`, `tongue → /l/` dazu? Davon hängt die Einschränkung bei `Ma` und `Il` ab.
2. Wie stabil ist `/l/` ↔ Bewegung außerhalb des Englischen?
3. Eine projektübergreifende Status-Taxonomie für Modellseiten (analog F/H/R-Anker/OFFEN) wäre Sache von `kueper-ecosystem`, nicht dieses Repos.

## 6. Quellenhinweis

Die Literaturangaben stammen aus dem KG-Candidate `RES-20261005-FBD8417A` (Abschnitt „Quellen“, mit DOI/URL). Die Primärquellen wurden für dieses Papier nicht erneut geöffnet; bei einer Übernahme in eine öffentliche Seite oder eine KUE-Publikation sind sie dort selbst zu prüfen. Vollständige Angaben:

- Blasi et al. 2016, PNAS 113(39), DOI 10.1073/pnas.1605782113
- Blum 2025/2026, Linguistic Typology, DOI 10.1515/lingty-2025-0050 (arXiv:2512.07543)
- Ćwiek et al. 2022, Phil. Trans. R. Soc. B 377, DOI 10.1098/rstb.2020.0390
- Dingemanse et al. 2015, Trends in Cognitive Sciences 19(10)
- Elsen, Németh & Kovács 2021, Language Sciences 85, DOI 10.1016/j.langsci.2021.101360
- Erben Johansson et al. 2020, Linguistic Typology 24(2), DOI 10.1515/lingty-2020-2034
- Klink 2000, Marketing Letters 11(1)
- Ohala 1984, Phonetica 41(1)
- Passmore et al. 2023, PLOS ONE 18(5), DOI 10.1371/journal.pone.0283218
- Sapir 1929, Journal of Experimental Psychology 12(3)
- weitere (Bergen 2004, Hamano 1998, Diffloth 1994, Suganuma et al., Westbury 2005/2018, Sidhu & Pexman 2018, Ultan 1978, Jakobson 1960) im Candidate

## Revisionen

- 09.12.2026: angelegt (EXT-KG-MISH-20261208-001, RES-20261005-FBD8417A).
