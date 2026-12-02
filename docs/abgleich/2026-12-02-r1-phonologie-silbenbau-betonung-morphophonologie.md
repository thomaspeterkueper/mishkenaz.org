# R1-Phonologie: Silbenbau, Betonung, Morphophonologie – Arbeitspapier v0.1 (02.12.2026)

**Arbeitsstand.** Hypothesenpapier, **keine Kanonänderung**. Kein Inventar, keine Orthographie und keine Website-Form wird geändert. Anlass: `EXT-KG-MISH-20261123-002` zum Research Candidate `RES-20260915-0CD0C163` (`kueper-knowledge-graph/research/candidates/`). Grundlage für Profil und Inventar: [`2026-11-24-r1-profilwahl-buchinventar-a10.md`](2026-11-24-r1-profilwahl-buchinventar-a10.md) (Weg C als Arbeitsgrundlage, A.10 maßgeblich) und der Prüfstand [`2026-11-16-r1-artikulatorische-phonologie-v01.md`](2026-11-16-r1-artikulatorische-phonologie-v01.md) (Regelformat §5). Bearbeitet die offenen Punkte `grammatik.astro` §10 („vollständige Morphophonologie an Morphemgrenzen“), `sprachgeschichte.astro` R1 („Silbenbau, Betonung“) und den Prüfschritt **MISH-PHON-A10-04**.

**Schichten.** **[R]** dokumentierte Sprachfakten (nach dem Candidate; dessen Quellen-IDs S… in Klammern) · **[H]** Übertragbarkeit auf R1 (prüfbare Hypothese) · **[F]** Mishkenaz-Setzung (bestehender Kanon, hier nur zitiert). Die Quellen wurden in diesem Schritt nicht selbst geöffnet; ihre Prüfung gehört zur Recherche-Prüfung (Lauf 2). Der Candidate stuft S4, S7 und S18 selbst als Enzyklopädie-Sekundärquellen ein.

## 1. Korpus: belegte Morphemgrenzen in R1 [F]

Alle Belege aus `grammatik.astro`, `woerterbuch.astro`, `rueckuebersetzung.astro`, `vektoren.astro`. Die Kanon-Orthographie schreibt Morphemgrenzen mit Bindestrich und zeigt **keine** Sandhi-Veränderung.

| Grenztyp | Belege | Auffälligkeit |
|---|---|---|
| V + V | *Saha-om*, *Saha-ath*, *Saha-il*, *Saha-ira*, *Sa-om*, *La-om*, *Ta-om*, *Ta-ira*, *Bi-om*, *Ori-il*, *U-ira*, *Pa-il*, *sa-i*, *ta-i*, *ku-i*, *sa-ona* | Hiat in der Schrift; Resonanzaspekte und *-ira* beginnen vokalisch |
| C + V | *Kin-il*, *essem-om* | Coda + vokalinitiales Suffix |
| V + C | *U-kora*, *Ta-vama*, *sa-mira*, *Saha-ira-om* (Kette) | stimmloser Stop *k* bzw. Sonorant/Gleitlaut im Anlaut des Suffixes |
| Präfix + Stamm | *wi-Saha-om* | Gleitlaut-Präfix vor Konsonant |
| Ta-Stille | *Ma'Ta'U*, *Pa'Ta*, *Om'Ta* | Apostroph = kurze Pause (`woerterbuch.astro`, `index.astro`); Realisierung in Galut-Schichten offen (`sprachgeschichte.astro`) |

## 2. Silbenbau

**[R]** WALS unterscheidet einfache (C)V-, mäßig komplexe und komplexe Silbenstrukturen; Südasien enthält beide Extreme (S12). Tamil: keine wortinitialen Cluster, wortfinal nur Sonoranten, Wurzelkanon (C)V(C) (S13, S14). Hindi-Urdu: initial nur Konsonant + Halbvokal, medial breite Cluster (S6); Gujarati: initial Cɾ, Cj, Cʋ, Cl, s + Stop, Dreiercluster überwiegend in Lehnwörtern (S7).

**[F]** Kanonformen zeigen offene Silben (*Sa*, *Ma*, *Saha*), Codas aus Sonoranten (*Kin*, *Lim*, *Tor*, *-om*, *-il*) und Obstruenten (*-ath*, *Sôveth*, *Vûrath*), initiale Cluster aus Konsonant + Gleitlaut (*Vya*) sowie Konsonant + Liquid oder s + Stop (*Flu*, *Tra*, *Ska*).

| ID | Hypothese [H] | Anwendungskontext | Gegenbeispiel / Prüfung | Status |
|---|---|---|---|---|
| R1-SYL-001 v0.1 | Kernkanon R1: **(C)V(C)**; Coda aus Sonoranten und stimmlosen Obstruenten (*-om*, *-il*, *Kin*, *-ath*) | Urgesten, Pronomen, Resonanzaspekte, Meta-Operatoren | stimmhafte Stop-Coda nur in *Log* (Vektorbereich V19–V34) – gilt sie nach **MISH-PHON-A10-02** als R1-Erbwort, entfällt die Einschränkung | Modellhypothese |
| R1-SYL-002 v0.1 | Initiale Cluster im Kern nur **C + Gleitlaut** (*Vya*); C + Liquid und s + Stop (*Flu*, *Tra*, *Ska*) gehören zu einer späteren oder gelehrten Schicht | Vektoren V19–V34 | hängt an **MISH-PHON-A10-02** (Lehnschicht-Prüfung); fällt, wenn diese Vektoren als R1-Erbwörter belegt sind | ungeprüft |
| R1-SYL-003 v0.1 | Wortfinale Obstruenten zulässig (*-ath*); keine Übernahme der tamilischen Sonorantenbeschränkung | Resonanzaspekt *-ath* | Kanonform *-ath* ist [F]; Weg A wäre Kanonentscheid (siehe Papier vom 24.11.) | im Konstruktionskanon belegt |

## 3. Morphophonologie an Morphemgrenzen

**[R]** Tamil *puṇarcci*: Gleitlauteinschub *y* nach vorderen, *v* nach hinteren Vokalen und nach *a* (*nari + ā → nariyā*, *pū + ā → pūvā*, *irukka + ē → irukkavē*); Gemination von anlautendem *k, c, t, p* nach vokal- oder sonantischem Auslaut, nach Akkusativ und Dativ obligatorisch, mit definierten Ausnahmen (S18, S20). Die tamilische Morphophonologie wird in der Literatur mit einer kleinen endlichen Regelmenge beschrieben (Subrahmanya 1977: vier Prozesstypen; Nirmala 1997: neun Basisregeln, beide nach S20). Sanskrit: Vokal-Sandhi mit Verschmelzung (*a + i → e*, *a + u → o*), Visarga-Regeln und überwiegend regressive Konsonantenassimilation; Oberflächenformen sind ohne Morphemgrenze mehrdeutig (S4, S18, S19). Gujarati: Tilgung eines stammfinalen /ə/ vor vokalinitialem Suffix, [ʋ]-Einschub zwischen Stamm- und Suffixvokal (S7). Maschinelle Sandhi-Prozessoren belegen die Formalisierbarkeit (S33).

| ID | Hypothese [H] | Wortpaare | Anwendungskontext | Gegenbeispiel / Prüfung | Status |
|---|---|---|---|---|---|
| R1-MPH-001 v0.1 | **Keine Vokalverschmelzung** an der Grenze Stamm + Resonanzaspekt bzw. Meta-Operator. Begründung: Verschmelzung nach Sanskrit-Muster würde die Aspekte unkenntlich machen (*Saha-om* / *Saha-ath* → \**Sahom* / \**Sahāth*), obwohl der Kanon sie als eigene, frei wählbare Positionen führt; zudem bleibt die Schreibung durchgehend getrennt | *Saha-om*, *Saha-ath*, *Saha-il*, *Saha-ira* | RES-Slot, Meta-Operatoren | eine Kanonform mit verschmolzenem Aspekt würde die Regel widerlegen | Modellhypothese |
| R1-MPH-002 v0.1 | Hiat V + V wird **phonetisch** durch einen homorganen Gleitlaut überbrückt: [j] nach *i*, [w]/[ʋ] nach *a, o, u* (tamilisches Muster). Rein phonetisch, **keine Schreibänderung**; Gleitlaute J/Y und V/W sind in A.10 vorhanden | *Bi-om* [bijom], *Ori-il* [orijil], *Saha-om* [sahawom], *U-ira* [uwira] | V + V im RES- und Pronomen-Slot (*sa-i*, *ta-ona*) | Konkurrenz: Hiat mit Glottalverschluss oder einfache Silbengrenze; bei *sa-i* und *ku-i* könnte der Gleitlaut die Form zu stark verändern – Hörprobe nötig | Modellhypothese |
| R1-MPH-003 v0.1 | **Ta-Stille blockiert jede Sandhi**: Am Apostroph findet weder Gleitlauteinschub noch Assimilation statt; die Pause ist eine prosodische Grenze höheren Rangs als der Bindestrich | *Ma'Ta'U*, *Pa'Ta*, *Om'Ta* | Komposita mit Ta-Stille | folgt aus der kanonischen Funktion „hörbare Grenze“ [F]; Abschwächung in Galut-Schichten bleibt eigener Prüfschritt (R1-PHON-004) | Modellhypothese |
| R1-MPH-004 v0.1 | **Gemination** eines anlautenden stimmlosen Stops nach vokalischem Auslaut (tamilisches Muster) gilt in R1 **nicht** regelhaft | *U-kora* (nicht \**U-kkora*), *Saha-* + *k*… nicht belegt | V + C im Meta-Operator-Slot | *Tessân* mit -ss- ist R4 (`rueckuebersetzung.astro`), kein R1-Beleg; erst eine R1-Form mit Grenzgemination würde die Regel kippen | Modellhypothese |
| R1-MPH-005 v0.1 | **Keine Schwa-Tilgung** nach Gujarati-Muster im R1-Kern, da kein Stamm mit auslautendem *ə* (*Avi*-Kern) vor vokalinitialem Suffix belegt ist; Regel bleibt als Kandidat für spätere Schichten offen | – | Stämme auf *ə* | sobald ein solcher Stamm belegt ist, neu prüfen | ungeprüft |
| R1-MPH-006 v0.1 | Präfix *wi-* bleibt vor Konsonant unverändert; vor Vokal phonetisch [wij] (Gleitlaut wie R1-MPH-002) | *wi-Saha-om* | NEG-Slot | kein Beleg *wi-* + Vokal im Korpus | ungeprüft |

**Endliches Regelset.** R1-MPH-001 bis -006 sind als geschlossene Liste formuliert: jede Regel nennt Grenztyp, Eingabe, Ausgabe und Blockierung. Das entspricht dem Format, das der Prüfstand §5 verlangt, und der in der Literatur belegten Beschreibbarkeit realer Sandhi-Systeme mit wenigen Regeln (S20, S33). Es behauptet nicht, dass R1 tatsächlich so funktioniert.

## 4. Betonung und Vokalquantität

**[R]** Die Lage ist in beiden Familien streitig: Für Hindi stehen ein gewichtssensitiver, vorhersagbarer Akzent (schwerste Silbe, finale Mora extrametrisch) und Férys Phrasensprachen-Analyse ohne lexikalischen Akzent gegeneinander (S6, S17). Für das Dravidische fehlt laut komparativer Darstellung ein Nachweis eines von Silbenprominenz unabhängigen Stresssystems; Christdas behandelt den Akzent im Tamil dagegen als zentral (S14). Vedische Metrik ist quantitierend und vom Akzent unabhängig (S15, S16) – Akzent und Vokallänge können getrennte Ebenen sein.

**[F]** Belegte Aussprachen mit Akzent (Buch v0.9, Anhang I): *Sôveth* [ˈsoːvɛθ], *Âmel* [ˈɑːmɛl], *Vûrath* [ˈvuːɾaθ], *Tessân* [tɛˈsɑːn]. A.10 führt Ā und Ō als Vokalpositionen.

| ID | Hypothese [H] | Daten | Gegenbeispiel / Prüfung | Status |
|---|---|---|---|---|
| R1-PROS-001 v0.1 | **Vokallänge ist eine eigene prosodische Projektionsebene** (`URGESTE → SEGMENT → [±lang]`), keine zusätzliche Geste | A.10: Ā, Ō; Anhang I: lange Vokale | Herkunft (lexikalisch oder positionsbedingt) bleibt **MISH-PHON-A10-03** | Modellhypothese |
| R1-PROS-002 v0.1 | Beobachtung, **keine Regel**: In allen vier belegten Wörtern trägt die Silbe mit Langvokal den Akzent, unabhängig von ihrer Stellung | 4 von 4 (*Sôveth*, *Âmel*, *Vûrath* initial; *Tessân* final) | zu wenig Daten; *Tessân* ist R4, die Schicht von *Sôveth*, *Âmel* und *Vûrath* ist nicht als R1 gesichert; die gewichtsbasierte Analyse ist schon für Hindi streitig | nicht als gesichert ausgeben |
| R1-PROS-003 v0.1 | Für Wörter ohne Langvokal (*Saha*, *Kin-il*) wird **keine** Betonungsregel gesetzt | – | erst nach Korpuserfassung (Prüfstand Schritte 1 und 3) | offen |

## 5. Was dieses Papier nicht tut

- Keine Wahl zwischen Weg A/B/C als Kanon; Weg C bleibt Arbeitsgrundlage (Papier vom 24.11.2026).
- Keine Änderung der Schreibung: Gleitlaute aus R1-MPH-002 und -006 sind phonetische Hypothesen.
- Keine Betonungsregel als gesichert; R1-PROS-002 ist eine Beobachtung an vier Wörtern.
- Keine Bedeutungsableitung aus Lautregeln (Prüfstand §5: keine empirische Ableitung von Moral).

## 6. Zur Entscheidung durch das Projekt

1. R1-MPH-001 (keine Vokalverschmelzung an RES- und Meta-Grenzen) – übernehmen als Konstruktionsregel?
2. R1-MPH-002 (Gleitlaut im Hiat) – Gleitlaut, Glottalverschluss oder reine Silbengrenze?
3. R1-MPH-003 (Ta-Stille blockiert Sandhi) – übernehmen?
4. R1-SYL-002 – erst nach MISH-PHON-A10-02 entscheiden.
5. Betonung – Korpus der Buchaussprachen erweitern, bevor eine Regel formuliert wird.
