# Indoarische Diaspora-Sprachen als reale Analogien – Arbeitspapier v0.1 (02.12.2026)

**Arbeitsstand.** Hypothesen- und Abgleichpapier, **keine Kanonänderung**. Keine Seite, kein Inventar, keine Bedeutung und keine Schreibung wird geändert. Anlass: `EXT-KG-MISH-20260831-002` zum Research Candidate `RES-20260822-69C82BFA` (`kueper-knowledge-graph/research/candidates/`). Ergänzt die Prüfmatrix [`2026-11-16-diachrone-sprachwerkstatt-r1-galut.md`](2026-11-16-diachrone-sprachwerkstatt-r1-galut.md) und das Phonologie-Papier [`2026-12-02-r1-phonologie-silbenbau-betonung-morphophonologie.md`](2026-12-02-r1-phonologie-silbenbau-betonung-morphophonologie.md).

**Schichten.** **[R]** dokumentierte Sprachfakten (nach dem Candidate; dessen Quellen-IDs S… in Klammern) · **[H]** Übertragbarkeit auf Mishkenaz (prüfbare Hypothese) · **[F]** Mishkenaz-Setzung (bestehender Kanon, hier nur zitiert). Die Quellen des Candidates wurden in diesem Schritt nicht selbst geöffnet; ihre Prüfung gehört zur Recherche-Prüfung (Lauf 2). Der Candidate stuft S14, S16 und S28 selbst als Sekundärquellen (Enzyklopädie, Bildungsressource) ein. Die Korrekturen in §3 beruhen auf Handbuchwissen zur indoarischen Lautgeschichte und sind dort ebenfalls gegen eine Grammatik zu prüfen.

## 1. Was die Website schon leistet [F]

Der Auftrag verlangt, die Mechanismen real zu verankern und die erfundene Morphologie ausdrücklich als Setzung zu kennzeichnen. Das ist zum großen Teil bereits umgesetzt:

| Stelle | Inhalt |
|---|---|
| `index.astro`, Kasten „Was real ist, was offen ist, was erfunden ist“ | Reale Grundlagen (Lautwandel, Kontakt, Koineisierung, Substrat/Adstrat), Romani und Domari als Vorbilder; Klima-Phonologie als „umstritten“; `-om/-ath/-il`, Ta-Konstante und G1–G6 ausdrücklich „erfunden … keine belegten indoarischen oder drawidischen Formen“ |
| `grammatik.astro`, „Epistemischer Status“ | dieselbe Trennung für Grammatik |
| `sprachgeschichte.astro`, Einleitung | R1 als Arbeitsrekonstruktion; reale Mechanismen nur als Methodenvergleich |

Offen ist damit nicht die Kennzeichnung, sondern **welche realen Analogien tragen** und welche aus dem Candidate nicht übernommen werden sollten. Das klärt dieses Papier.

## 2. Mechanismen: was real belegt ist und wofür es in Mishkenaz taugt

| Mechanismus [R] | Realer Fall | Anwendung auf Mishkenaz [H] |
|---|---|---|
| **Schichtung durch aufeinanderfolgende Kontaktsprachen** | Romani: indoarischer Kernwortschatz, darüber iranische, armenische und griechische Lehnschichten, danach je Dialekt europäische Kontaktsprachen; die griechische Schicht ist allen Dialekten gemeinsam (S16, S17) | Galut-Schichten als **Lehnschichten über einem gemeinsamen R1-Kern**. Prüfbar: Jede G-Schicht braucht eigene Lehnwörter, die in den anderen Schichten fehlen. Ein Lehnwort, das in allen Schichten vorkommt, gehört in eine gemeinsame Vor-Galut-Phase |
| **Koineisierung** (Mischung, Einebnung, Vereinfachung, Reallokation; drei Generationen) | koloniale Englischvarietäten; Früh-Romani als vergleichsweise einheitliche Sprache im byzantinischen Raum vor der Streuung (S8, S9, S17) | eine **Früh-Galut-Koine** zwischen R1 und den Verzweigungen. Reallokation erklärt, warum eine Variante in einer Schicht eine neue Funktion bekommt – Kandidat: `-ira` (Anziehung in Galut, Selbstreflexion im Kanon, MISH-DIA-002) |
| **Gründerprinzip** | Merkmale der ersten Siedlergeneration prägen das spätere Vernakular überproportional (S19) | Wer zuerst in einem Galut-Raum ankam, bestimmt die Schicht. Erzählerisch nutzbar, sprachlich nur mit Belegen aus der Romanwelt zu setzen |
| **Substrat- gegenüber Entlehnungseinfluss** | Thomason & Kaufman: Entlehnung beginnt beim Wortschatz, Substrat-Interferenz bei Sprachwechsel zuerst in Lautung und Syntax (S20) | Unterscheidet zwei Galut-Typen: Gemeinschaften, die Mishkenaz **behalten** und entlehnen (Wortschatz zuerst), und solche, die zur Umgebungssprache **wechseln** und nur Lautung, Lieder und Formeln behalten |
| **Grammatischer Umbau unter Kontakt** | Domari: indoarisch, unter Arabisch stark umgebaut (Wortstellung, Konjunktionen, Phoneme); Saurashtra in Tamil Nadu: indoarischer Wortschatz, unter Dravidisch umgebaute Grammatik (S18, S28) | Vorbild für **G2 Galut-Sahara** (arabischer Kontakt): Umbau von Satzbau und Funktionswörtern, Erhalt des Kernwortschatzes |
| **Reduktion auf Wortschatz in fremder Grammatik** | Romani in Britannien: neben Romani-Dialekten Varietäten mit Romani-Wortschatz in englischer Grammatik (Para-Romani; nicht im Candidate, Handbuchwissen) | Vorbild für **G3 Galut-Eil**: Überleben in Liedern und Einzelwörtern ohne vollständige Grammatik – passt zum Kanonsatz „Man trägt keine vollständige Sprache mit sich, wenn man flieht. Man trägt Lieder.“ |
| **Erhalt von Archaismen bei abgerissener Verbindung** | Judenspanisch: nach 1492 alt-spanische Laute erhalten, Kontakt mit Türkisch, Griechisch, Slawisch (S12, S13) | Vorbild für **G1 Galut-Bri'ith** (Liturgie, Schutzformeln): Formeln konservativer als Alltagsrede; deckt die offene Frage der Prüfmatrix für G1 |
| **Gelehrte Rückentlehnung** | Neuindoarische Sprachen übernehmen Wörter unverändert aus dem Sanskrit neben ererbten, lautlich gewandelten Formen (Tatsama neben Tadbhava; nicht im Candidate, Handbuchwissen) | Vorbild für **G4 Galut-Saraswath** (Systematisierung): Dubletten aus ererbter und gelehrt zurückgeholter Form; deckt die offene G4-Frage „morphologische Neuerung oder philosophische Neudeutung“ |
| **Areale Konvergenz** | südasiatischer Sprachbund (Retroflexe, Verbendstellung, Quotativ), Retroflexion als dravidischer Substrat- oder Konvergenzeffekt – streitig (S21, S22, S27) | nur für den **Herkunftsraum** von R1 relevant; keine Folgerung für die Galut-Schichten |
| **Klima und Lautsystem** | Everett u. a.: Ton ↔ Luftfeuchte, Ejektive ↔ Höhenlage – umstritten, nicht repliziert (S4–S7) | bleibt, wie auf der Website, **Gestaltungsidee, kein Befund**. Für G5 Galut-Yin keine Tonphoneme aus Klima ableiten |

Für **G6 Galut-Endia** (digitale Welt) gibt es keine historische Diaspora-Analogie; Register- und Normierungsfragen bleiben in der Prüfmatrix.

## 3. Morphologische „Anker“ aus dem Candidate – geprüft

Der Candidate schlägt drei reale Morpheme als „reale Analogien“ vor. Zwei davon tragen nur als Formanklang, einer beruht auf einer Fehlzuordnung.

| Vorschlag des Candidates | Realer Befund [R] | Verhältnis zum Kanon [F] | Empfehlung [H] |
|---|---|---|---|
| Tamil Lokativ `-il` als Anker für `-il` | Tamil `-il` ist ein realer Lokativ („in, an“: *vīṭṭ-il* „im Haus“) (S26) | `-il` ist ein **Resonanzaspekt** („suchend · offen · werdend“), kein Ortskasus | nur als **Formanklang** nennen, nicht als Herkunft. Eine Ableitung „Lokativ → offene Relation“ wäre eine neue Kanonbehauptung und Sache des Projekts |
| vedisches Nominalsuffix `-tha-/-atha-` als Anker für `-ath` | reales Primärsuffix zur Bildung von Handlungs- bzw. Tätigkeitsnamen (S25) | `-ath` ist Resonanzaspekt „dissonant · nicht tragend“ | nur **Formanklang**; Funktion (Nominalbildung) und Kanonfunktion (Haltung zur Relation) haben nichts gemeinsam |
| dentales `-t-` als Perfektiv-/Vergangenheitsmarker als Anker für die **Ta-Konstante** | Sanskrit-Partizip `-ta-` (*kṛ-ta-* „getan“); Tamil-Vergangenheit `-t-/-tt-` (*cey-t-ēn* „ich tat“) (S23, S24, S26) | Die **Ta-Konstante ist kein Tempus- oder Aspektmorphem**: `Ta` ist Urgeste und Vektor V17 „Gegenüber, Grenze, das Andere“; die Ta-Stille macht in *Ma'Ta'U*, *Pa'Ta*, *Om'Ta* die Grenze hörbar (`index.astro`, `woerterbuch.astro`) | **nicht übernehmen.** Die Zuordnung verwechselt eine Bedeutungskonstante mit einem Vergangenheitssuffix |

**Korrektur zur „Konstanz“ des dentalen `-t-`.** Der Candidate nennt den Weg „Sanskrit `-ta-` → neuindoarischer Perfektiv (Hindi/Gujarati/Marathi)“ als Beleg dafür, dass das `-t-` durch die Schichten erhalten bleibt. Das trifft so nicht zu: Im Mittelindoarischen schwinden einfache Verschlusslaute zwischen Vokalen; das `-t-` des Partizips geht dabei verloren (Hindi Perfektiv *kiyā* „tat“, ohne `-t-`). Das `-t-` in Hindi *kartā* „tuend“ stammt aus dem Präsenspartizip `-nt-`, also aus einer anderen Quelle und mit imperfektiver Funktion; das Marathi-Präteritum bildet mit `-l-`. Erhalten bleibt ein Dental dagegen gerade in der Diaspora-Sprache **Romani** (Perfektivstämme mit `-d-/-t-/-l-`, etwa *kerd-* „getan“). Als reale Analogie taugt das `-t-` deshalb höchstens für den allgemeinen Gedanken „ein altes Morphem überdauert in einer Diaspora-Sprache, während es im Herkunftsraum schwindet“ – nicht für die Ta-Konstante.

## 4. Formulierungsvorschlag für die Website

Kein Eingriff in diesem Schritt. Falls das Projekt die realen Analogien sichtbar machen will, genügt ein Satz im Kasten „Was real ist …“ (`index.astro`) oder unter „Epistemischer Status“ (`grammatik.astro`):

> Reale Vergleichsfälle betreffen Mechanismen, nicht Formen: Lehnschichten (Romani), Umbau unter Kontakt (Domari, Saurashtra), Erhalt alter Formeln (Judenspanisch) und gelehrte Rückentlehnung (Sanskrit-Lehnwörter im Neuindoarischen). Klanglich erinnert `-il` an den tamilischen Lokativ und `-ath` an ein vedisches Suffix; eine Herkunft ist damit nicht behauptet.

## 5. Was dieses Papier nicht tut

- Keine neue Bedeutung, Herkunft oder Lautregel für `-om`, `-ath`, `-il` oder die Ta-Konstante.
- Keine Zuordnung realer Völker oder Sprachen als Vorfahren der Galut-Gemeinschaften; die Fälle in §2 sind Mechanismusvergleiche.
- Keine Festlegung der Zahl oder Reihenfolge der Galut-Schichten; G1–G6 bleiben Setzung und keine Kette (`sprachgeschichte.astro`).
- Keine Tonphoneme oder Klimaregeln für G5.

## 6. Zur Entscheidung durch das Projekt

1. Satz aus §4 auf der Website ergänzen – ja, nein, anderer Ort?
2. Formanklang `-il` ~ Tamil `-il` und `-ath` ~ vedisch `-tha-`: offen benennen (§4) oder ganz unerwähnt lassen, damit keine Herkunft hineingelesen wird?
3. Früh-Galut-Koine (§2) als Zwischenschicht zwischen R1 und G1–G6 in die Prüfmatrix aufnehmen?
4. Zwei Galut-Typen nach Thomason & Kaufman (Bewahren und Entlehnen gegenüber Sprachwechsel mit Restformeln): als Ordnungsachse für die Schichtprofile nutzen?
5. Romani-Perfektiv als Analogie für „Erhalt in der Diaspora, Schwund im Herkunftsraum“ – für einen konkreten R1-Erbbestand verwenden oder nur als Methodenbeispiel?
