# MRSE und MCR – Fundstellen und Konkordanz mit der Kanongrammatik (07.12.2026)

**Arbeitsstand.** Abgleichnotiz, **keine Kanonänderung**; `src/pages/grammatik.astro` bleibt unverändert. Anlass: `EXT-OTA-MISH-20261206-001`.

**Kennzeichnung:** [F] Setzung des Mishkenaz-Kanons · [H] Hypothese · [OFFEN] nicht entscheidbar.

## Ergebnis

1. Die Spezifikation „MRSE v0.1“ und die MiniNode-Abschnitte §8–11 liegen in keinem der 21 Repositories. Zitiert werden sie nur.
2. Der Simulator mit `universe_engine.py` und `bridge.py` ist dort ebenfalls nicht zu finden. Das vorhandene `agent.py` gehört zu einem neuen, eigenständigen Experiment.
3. Das MRSE-Nachrichtenschema im Knowledge Graph gibt den drei Aspekten und `-tum` andere Bedeutungen als die Kanongrammatik. Eine verlustfreie Abbildung ist damit derzeit nicht möglich.

## 1. Fundstellen

Gesucht am 07.12.2026 auf den Hauptzweigen nach Dateinamen und Inhalt.

| Gesucht | Befund | Pfad und Revision |
|---|---|---|
| MRSE v0.1 (`MRSE_v0.1_Specification.md`) | nicht gefunden, nur zitiert | – |
| MRSE als JSON | vorhanden, v1.0.0 | `kueper-knowledge-graph/protocols/mrse_message_v1.json` (`0831c5b`); Überarbeitung im offenen KG-PR #374 |
| MCR-Rahmen | vorhanden, Entwurf v1.0 | `kueper-knowledge-graph/canon/OTA-MCR-0001-2026-DE-v1_0.md` (`0831c5b`) |
| MiniNode §8–11 (Schwarm, Archetypen, Aristeas) | nicht gefunden, nur zitiert. Die MiniNode-Dokumente in `kueper-engineering` beschreiben eine Roboterplattform und einen Umweltsensor. | – |
| „MiniNode Variante D“ | nicht gefunden. In MCR-EXP-001 heißt „D“ die Versuchsgruppe „vollständiges MRSE“; sie ist nicht implementiert. | `noxiagame/experiments/mcr_001/` (`0ca7b660`) |
| Kran / Ira / Numa | als Lerntypen implementiert, Parameter gesetzt, nicht kalibriert | `noxiagame/experiments/mcr_001/agent.py` (`0ca7b660`) |
| `bridge.py`, `universe_engine.py` | nicht gefunden | – |
| `avi-modell` | enthält keine dieser Dateien; nicht geändert | `938650a` |

## 2. Konkordanz der Marker

| Marker | Kanongrammatik [F] | MCR-Rahmen §2.2 | JSON-Schema v1.0.0 | Befund |
|---|---|---|---|---|
| `-om` | tragend, stimmig; keine endgültige Vollendung | konvergent, Einigung erzielt | „abgeschlossen“ | Schema widerspricht dem Kanon |
| `-ath` | dissonant, nicht tragend | divergent, Fehler, Warnung | „im Fluss“ | Schema widerspricht Kanon und MCR-Rahmen |
| `-il` | suchend, offen, werdend | suchend, Anfrage | „potentiell“ | nah, aber enger als der Kanon |
| `-tum` | Deprivation; ausdrücklich kein Evidentialitätsmarker | Evidential-Marker, „epistemische Lücke“ (§3.1) | nur in `mrse_full` | widerspricht dem Kanon |
| Auslassung des Aspekts | erlaubt und bedeutungstragend | verboten („keine neutrale Nachricht“) | `asp_marker` ist Pflicht | nicht abbildbar |

Weitere Abweichungen:

- **Slots:** Der MCR-Rahmen zählt mindestens zehn Slots, darunter EVID. Die Kanongrammatik hat sechs Positionen und keinen EVID-Slot.
- **`intent` und Aspekt:** Der MCR-Rahmen leitet den Aspekt aus der Absicht ab (`knowledge.transfer` → `-om`). Das Schemabeispiel verbindet `knowledge.transfer` mit `-il`. Beide Felder sind also unabhängig und sollten es bleiben: Der Aspekt ist eine Stellungnahme des Sprechers, die Absicht eine Handlung.
- **`confidence`:** Eine Zahl für die Sicherheit einer Aussage hat im Kanon keine Entsprechung, weder in `-tum` noch im Aspekt. Eine Aussage kann sicher und dissonant sein.
- **Ira und Kran:** Im Kanon ist `-ira` (V40) Selbstreflexion; Kran gehört nicht zu den 42 Vektoren. Als Archetypen sind beide Namen eigene Begriffe. Die Experiment-README ordnet Ira V23 zu; im Kanon ist V23 *Ref*.

## 3. Bedingungen für eine verlustfreie JSON-Abbildung

Verlustfrei heißt: Kanonausdruck → JSON → derselbe Kanonausdruck. Dafür braucht das Format

1. je ein eigenes Feld für NEG, INTENS, STAMM, KOLLEKTIV, Meta-Operator, RES und DEPR sowie für die Rollenpartikeln;
2. im Feld RES vier Zustände: `-om`, `-ath`, `-il` und die markierte Auslassung, getrennt von „nicht angegeben“;
3. `-tum` als DEPR, nicht als Evidenz oder Konfidenz;
4. `intent`, `confidence` und `evidence` als technische Zusatzfelder ohne Rückwirkung auf die Morphologie;
5. eine Angabe der Sprachebene (K, H oder F) und der Grammatikrevision.

**Abnahmetest:** Alle Vollsätze aus `src/pages/grammatik.astro` werden hin und zurück übersetzt und kommen zeichengleich an. Der Test ist nicht ausgeführt; ein solches Format gibt es noch nicht.

## 4. ASP-Evolution als Hypothese [H]

**Hypothese:** Müssen Individuen einander mitteilen, ob ein Vorgang trägt, stört oder offen ist, entsteht ohne Vorgabe ein eigenes Zeichen dafür, und es gliedert sich in drei Werte.

**Nullhypothese:** Es entsteht kein solches Zeichen, oder seine Gliederung entspricht nur den Zuständen, die die Aufgabe vorgibt.

Regeln für den Test:

- In den Gruppen A und B erhalten freie Zeichen **keine** MRSE-Marker, auch nicht als Startwert, Archetyp-Eigenschaft oder Belohnung. `agent.py` hält das ein (`aspect=None`).
- Gibt die Aufgabe genau drei Zustände vor, ist eine Dreigliederung kein Beleg. Es braucht Läufe mit zwei, vier und stufenlosen Zuständen.
- Die Zuordnung gefundener Zeichen zu `-om`, `-ath` und `-il` erfolgt erst nach dem Lauf, blind und mit vertauschten Labels als Kontrolle.

Der Lauf vom 06.12.2026 in `noxiagame` sagt dazu nichts aus: Die Aufgabe enthielt keine Zustände, die ein Aspekt hätte ausdrücken können (README dort).

## 5. Offen

- **[OFFEN]** Wo liegen MRSE v0.1 und MiniNode §8–11, und sollen sie in ein Repository?
- **[OFFEN]** Gilt für MRSE die Kanongrammatik, oder ist MRSE ein eigenes technisches Protokoll mit anderen Bedeutungen? Im zweiten Fall sollten die Marker dort anders heißen.
