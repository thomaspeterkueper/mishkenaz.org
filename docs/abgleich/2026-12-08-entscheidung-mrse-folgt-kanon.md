# Entscheidung: MRSE folgt der Kanongrammatik (08.12.2026)

**Arbeitsstand.** Entscheidungsnotiz, **keine Kanonänderung**; `src/pages/grammatik.astro` bleibt unverändert. Bezug: `EXT-OTA-MISH-20261206-001`, Konkordanznotiz `docs/abgleich/2026-12-07-mrse-mcr-konkordanz.md`.

**Kennzeichnung:** [F] Setzung des Mishkenaz-Kanons · [E] Entscheidung · [OFFEN] nicht entschieden.

## Entscheidung [E]

Thomas Küper hat am 08.12.2026 entschieden: **MRSE ist kein eigenes Protokoll mit eigenen Bedeutungen. Es folgt der Kanongrammatik.** Damit ist die zweite offene Frage der Konkordanznotiz beantwortet.

Daraus folgt für alle technischen Ableitungen (Nachrichtenschema, MCR-Rahmen, Experimente):

| Marker | Bedeutung nach Kanon [F] | Folge für MRSE |
|---|---|---|
| `-om` | tragend, stimmig; keine endgültige Vollendung | ersetzt „konvergent“ und „abgeschlossen“ |
| `-ath` | dissonant, nicht tragend; kann Veränderung auslösen | ersetzt „divergent“, „Fehler“ und „im Fluss“ |
| `-il` | suchend, offen, werdend | ersetzt „Anfrage“ und „potentiell“ |
| Auslassung | erlaubt und bedeutungstragend; kein vierter Aspekt, nicht gleich `-il` | „keine neutrale Nachricht“ entfällt; die Auslassung ist ein eigener Feldwert |
| `-tum` | Deprivation (DEPR); kein Evidential, kein Aspekt | eigenes Feld `depr`, nicht Evidenz oder Konfidenz |

Weiter gilt: Die Aspekte sind eine Stellungnahme des Sprechers, keine Stufenleiter von `-il` zu `-om`. `intent`, `confidence` und `evidence` sind technische Zusatzfelder ohne Rückwirkung auf die Morphologie. Einen EVID-Slot gibt es nicht.

## Umsetzung außerhalb dieses Repositorys

| Ort | Änderung | Revision |
|---|---|---|
| `kueper-knowledge-graph/protocols/mrse_message_v1.json` | Schema v1.1.0: Aspekt-Enum mit markierter Auslassung, Feld `depr`, `grammar_revision`, `language_layer` (K/H/F), Vektoren V00–V41; alte Felder `epistemic_marker` und `evidential_marker` als veraltet markiert | `5fef6ac` |
| `kueper-knowledge-graph/protocols/mrse_message_validation.py` und Tests | Prüft u. a., dass `-tum` nur als DEPR vorkommt und die Auslassung keine Kompaktform erhält | `5fef6ac` |
| `kueper-knowledge-graph/protocols/MRSE-Angleichung-Kanon.md` | Abweichungsliste MRSE v0.1 → Kanon mit Status umgesetzt oder offen | `5fef6ac` |
| `kueper-knowledge-graph/canon/OTA-MCR-0001-2026-DE-v1_0.md` | Bedeutungen und Stufenmodell angeglichen; alte Zuordnungen als historisch gekennzeichnet | `5fef6ac` |
| `noxiagame/experiments/mcr_002` bis `mcr_005` | Hinweis: Die Testbelegung der Zeichen war nicht kanonisch; Ergebnisse gelten für die Zeichen, nicht für die Kanonbedeutungen. Vorab-Festlegungen unverändert | `9d0b115` |
| `overtime-archive.org`, OTA-SCI-0124-2026-DE | v1.0.1 mit demselben Hinweis | `0fef1f9` |

## Was das nicht bedeutet

- Der Kanon übernimmt nichts aus MRSE v0.1. Die Richtung ist einseitig: MRSE passt sich an.
- Die Bedingungen für eine verlustfreie JSON-Abbildung (Konkordanznotiz §3) sind **nicht** erfüllt. Schema v1.1 deckt Aspekt, DEPR, Sprachebene und Revision ab; eigene Felder für NEG, INTENS, KOLLEKTIV, Meta-Operator und Rollenpartikeln fehlen noch. Der Abnahmetest (alle Vollsätze aus `grammatik.astro` hin und zurück) ist nicht ausgeführt.
- Die Experimente MCR-EXP-002 bis 005 sagen nichts über die Kanonbedeutungen der Marker. Sie belegen Konventionsbildung, Engpasswirkung und Kontaktverhalten für drei frei belegte Zeichen.

## Antwort auf die erste offene Frage (Stand 08.12.2026)

| Gesucht | Befund |
|---|---|
| MRSE v0.1 | liegt im claude.ai-Projekt „Mishkenaz“ (`MRSE_v0.1_Specification.md`), in keinem Repository |
| MiniNode §8–11 | weiterhin weder in einem Repository noch im claude.ai-Projekt gefunden |
| Simulator mit `bridge.py`, `universe_engine.py` | weiterhin nicht gefunden |

## Offen

- **[OFFEN]** Soll MRSE v0.1 als historisches Dokument in ein Repository? Vorschlag: `kueper-knowledge-graph/protocols/history/`, unverändert und als überholt gekennzeichnet.
- **[OFFEN]** Strukturelle Punkte, die der Kanon selbst offen lässt (Kanongrammatik §10), werden in MRSE erst nach ihrer Klärung abgebildet. Bis dahin bleibt MRSE bei Schema v1.1.
- **[OFFEN]** Die Kompaktnotation (`mrse_full`) hat keine Form für die markierte Auslassung. Eine Form dafür wäre eine Kanonfrage und wird hier nicht gesetzt.
